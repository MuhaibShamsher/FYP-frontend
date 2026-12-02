# WebSocket Pipeline Implementation Guide

## Overview

This document describes the auto-transition websocket pipeline implementation for the ARMOR three-stage scanning process: **Scan → Risk Assessment → Compliance Inspection**.

## Architecture

The implementation uses Redux middleware to orchestrate sequential WebSocket connections across three stages. Each stage listens for completion signals, extracts the next-stage ID from `pipeline_meta`, and automatically transitions to the next socket.

### Key Design Decisions

- **Per-resource middleware pattern**: Each stage (`scan`, `risk`, `compliance`) has its own middleware managing one WebSocket instance.
- **Persisted Redux state**: Active IDs are stored in `activeIds` slice and persisted via Redux Persist, enabling recovery across page reloads mid-pipeline.
- **Atomic dispatch ordering**: Within `onMessage` handlers, state updates and next-stage opens are dispatched synchronously for deterministic sequencing.
- **Graceful cleanup**: `clearActiveIds` is included in all `closeActions`, so when the pipeline completes or errors, clearing the state closes all sockets and removes persisted data.

---

## Implementation Changes

### 1. Enhanced `activeIdsSlice` Actions

**File**: `src/store/slices/activeIdsSlice.ts`

Added two new explicit stage-transition actions:

- `riskStarted(id: string)` — Stores `riskAssessmentId` and signals risk middleware to open.
- `complianceStarted(id: string)` — Stores `complianceId` and signals compliance middleware to open.

These complement the existing `setActive*Id` actions and clarify intent in the middleware orchestration.

**Persisted State Shape**:

```typescript
{
  scanId: string | null;
  riskAssessmentId: string | null;
  complianceId: string | null;
}
```

---

### 2. Updated `scanSocketMiddleware`

**File**: `src/store/middleware/scanSocketMiddleware.ts`

**Changes**:

- Imports `riskStarted` from activeIds slice.
- `onMessage` handler on `status === 'completed'`:
  1. Validates and extracts `risk_assessment_id` from `msg.data.pipeline_meta.risk_assessment_id`.
  2. Dispatches `riskStarted(riskAssessmentId)` to store the ID and signal risk middleware.
  3. Logs transition: `[WS-SCAN] Transitioning to risk stage: <id>`.
  4. Returns `'close'` to close the scan socket.

**Flow**:

```
scan_update { status: "COMPLETED", pipeline_meta: { risk_assessment_id: "uuid" } }
  ↓ onMessage
  ├─ dispatch(baseApi.util.invalidateTags(...))
  ├─ dispatch(riskStarted("uuid"))  ← Stores ID and triggers risk middleware
  └─ return 'close'  ← Closes scan socket
```

---

### 3. Updated `riskSocketMiddleware`

**File**: `src/store/middleware/riskSocketMiddleware.ts`

**Changes**:

- `openAction` changed from `scanStarted` to `riskStarted`.
  - Ensures risk socket opens **only** when transitioning from scan, not on every scan start.
- Imports `complianceStarted` from activeIds slice.
- `onMessage` handler on `status === 'completed'`:
  1. Extracts `compliance_assessment_id` from `msg.data.pipeline_meta.compliance_assessment_id`.
  2. Dispatches `complianceStarted(complianceAssessmentId)` to store the ID and signal compliance middleware.
  3. Logs transition: `[WS-RISK] Transitioning to compliance stage: <id>`.
  4. Returns `'close'` to close the risk socket.

**Flow**:

```
assessment_update { status: "COMPLETED", pipeline_meta: { compliance_assessment_id: "uuid" } }
  ↓ onMessage
  ├─ dispatch(baseApi.util.invalidateTags(...))
  ├─ dispatch(complianceStarted("uuid"))  ← Stores ID and triggers compliance middleware
  └─ return 'close'  ← Closes risk socket
```

---

### 4. Updated `complianceSocketMiddleware`

**File**: `src/store/middleware/complianceSocketMiddleware.ts`

**Changes**:

- `openAction` changed from `scanStarted` to `complianceStarted`.
  - Ensures compliance socket opens **only** when transitioning from risk, not on every scan start.
- `onMessage` handler on `status === 'completed'`:
  1. Dispatches `clearActiveIds()` to clear all persisted active IDs.
  2. Invalidates cache tags for compliance results.
  3. Logs pipeline completion: `[WS-COMPLIANCE] Pipeline complete, clearing active IDs`.
  4. Returns `'close'` to close the compliance socket.

**Flow**:

```
compliance_update { status: "COMPLETED" }
  ↓ onMessage
  ├─ dispatch(baseApi.util.invalidateTags(...))
  ├─ dispatch(clearActiveIds())  ← Clears persisted state, closes all sockets
  └─ return 'close'  ← Closes compliance socket
```

---

## Usage Pattern

### Initiating the Pipeline

1. User triggers a new scan via REST API: `POST /api/shared/scans/` → receives `scan_id`.
2. Dispatch `scanStarted(scan_id)` action to begin Stage 1.
   - Scan middleware opens WebSocket: `ws://<backend>/ws/scans/<scan_id>/?token=<jwt>`.
3. Listen to `scan_update` events and show progress in UI.

### Stage 1 → Stage 2 Transition

When scan completes:

```json
{
  "type": "scan_update",
  "data": {
    "status": "COMPLETED",
    "pipeline_meta": {
      "risk_assessment_id": "new-uuid-for-stage-2"
    }
  }
}
```

- Scan middleware extracts `risk_assessment_id` and dispatches `riskStarted(id)`.
- Redux middleware chain processes `riskStarted` → Risk middleware opens WebSocket.
- Scan socket closes automatically.

### Stage 2 → Stage 3 Transition

When risk assessment completes:

```json
{
  "type": "assessment_update",
  "data": {
    "status": "COMPLETED",
    "pipeline_meta": {
      "compliance_assessment_id": "new-uuid-for-stage-3"
    }
  }
}
```

- Risk middleware extracts `compliance_assessment_id` and dispatches `complianceStarted(id)`.
- Redux middleware chain processes `complianceStarted` → Compliance middleware opens WebSocket.
- Risk socket closes automatically.

### Stage 3 Complete → Pipeline Finalized

When compliance inspection completes:

```json
{
  "type": "compliance_update",
  "data": {
    "status": "COMPLETED"
  }
}
```

- Compliance middleware dispatches `clearActiveIds()`.
- `clearActiveIds` is in `closeActions` → middleware teardown is triggered.
- All persisted IDs are cleared → Redux Persist removes the state.
- Compliance socket closes automatically.
- UI should navigate to results dashboard or show completion toast.

---

## Persistence & Recovery

### On Page Reload During Pipeline

1. `persist/REHYDRATE` action fires → Redux Persist restores `activeIds` state.
2. Each middleware's `getPersistedId` reads the active ID from `activeIds` slice.
3. `createSocketMiddleware` attempts reconnection using the persisted ID.
4. If auth token is expired, `ensureAccessToken` attempts refresh; on failure, user is logged out.

**Example Rehydrate Handlers**:

- Scan: `getPersistedId` returns `state.scanSession?.scanId` (from scanSessionSlice).
- Risk: `getPersistedId` returns `state.activeIds?.riskAssessmentId`.
- Compliance: `getPersistedId` returns `state.activeIds?.complianceId`.

### Cleanup

When the pipeline completes (stage 3 COMPLETED or error):

- Dispatch `clearActiveIds()` explicitly, or let middleware teardown trigger it.
- Persisted state is cleared → future reloads won't attempt reconnection.
- All sockets are closed.

---

## Error Handling

### Stage Failure

If any stage fails (e.g., `status === 'failed'` or `status === 'cancelled'`):

- Return `'close'` to close the current socket.
- Do **not** dispatch the next-stage action.
- Persist the failure in Redux state for UI to display.
- User can retry the scan or cancel the entire pipeline.

**Recommended UX**:

- Show error toast: `"Scan failed: <error_message>"`.
- Keep persisted state intact so user can retry without re-entering parameters.
- Provide "Retry" or "Cancel" buttons that dispatch `scanReset()` or `clearActiveIds()`.

### Auth Failure (Code 4001)

- Middleware catches 4001 close code.
- Attempts token refresh via `ensureAccessToken`.
- On refresh failure: dispatches `logout()` + calls `onAuthFailure` (which clears active IDs).
- User is logged out; pipeline state is cleared.

### Network Errors

- Reconnect logic with exponential backoff (future improvement).
- Guard against rapid reconnect loops with jitter and attempt caps.

---

## Testing Checklist

### Unit Tests

- [ ] Verify `riskStarted` action stores `riskAssessmentId` correctly.
- [ ] Verify `complianceStarted` action stores `complianceId` correctly.
- [ ] Test scan `onMessage`: COMPLETED with valid `pipeline_meta` → dispatches `riskStarted`.
- [ ] Test risk `onMessage`: COMPLETED with valid `pipeline_meta` → dispatches `complianceStarted`.
- [ ] Test compliance `onMessage`: COMPLETED → dispatches `clearActiveIds`.

### Integration Tests

- [ ] Happy path: scan COMPLETED → risk opens → risk COMPLETED → compliance opens → compliance COMPLETED → pipeline finishes.
- [ ] Rehydrate mid-pipeline: simulate reload during stage 2 → expect reconnection to risk socket.
- [ ] Error scenarios: scan FAILED → verify socket closes, next stage doesn't open.
- [ ] Auth failure: 4001 on any stage → expect logout, `clearActiveIds`, pipeline reset.

### Manual Testing

- [ ] Start a scan via UI → observe progress bar updates.
- [ ] When scan completes, observe immediate transition to risk stage in Redux DevTools.
- [ ] When risk completes, observe transition to compliance stage.
- [ ] When compliance completes, observe pipeline finishes and results page loads.
- [ ] Refresh browser mid-stage 2 → expect reconnection to risk socket and continued progress.

---

## Future Improvements

1. **Exponential backoff + jitter**: Prevent thundering reconnects if stages fail repeatedly.
2. **Observability**: Emit counters/metrics for transition success/failure rates.
3. **Coordinator pattern**: If multi-pipeline support is needed, consider a single state machine managing all three stages atomically.
4. **Timeout guards**: Set reasonable timeouts per stage to detect stalled pipelines and surface errors.
5. **Token security**: Move JWT from URL query param to header or cookie-based auth if backend supports it (mitigates token exposure in logs).

---

## Summary

The implementation leverages Redux Persist and per-middleware orchestration to deliver a seamless, recoverable three-stage pipeline:

1. **Minimal changes**: Localized to middleware `onMessage` handlers and actions.
2. **Atomic transitions**: Synchronous dispatch ordering ensures deterministic state handoff.
3. **Persistent & resilient**: Auto-recovery on page reload, graceful cleanup on completion or error.
4. **Observable**: Debug logs at each transition for easy troubleshooting.
