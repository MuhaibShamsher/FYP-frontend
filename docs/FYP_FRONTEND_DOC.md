# ARMOR Frontend - System Design & Architecture Documentation

## 1. System Overview

The ARMOR frontend serves as the user-facing dashboard for our security pipeline. We built it to give users a clear, interactive way to manage network scans, review risk assessments, check compliance, and manage threat intelligence feeds. Under the hood, it acts as the presentation layer for the ARMOR ecosystem, communicating directly with our Django backend to orchestrate the heavy lifting of the security scans.


**System Structure & Data Flow Overview:**
```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': 'transparent', 'primaryBorderColor': '#f9fafb', 'primaryTextColor': '#f9fafb', 'lineColor': '#f9fafb', 'actorBorder': '#f9fafb', 'actorBkg': 'transparent', 'noteBkgColor': 'transparent', 'noteTextColor': '#f9fafb', 'noteBorderColor': '#f9fafb'}}}%%
sequenceDiagram
    actor User
    participant Component as React Components
    participant Redux as State Store (Redux)
    participant API as API Layer (RTK)
    participant WS as WebSocket Middleware
    participant Backend as Django Backend

    Note over User,Backend: 1. Authentication Phase
    User->>Component: Enter Login Credentials
    Component->>API: POST /auth/login
    API->>Backend: Authenticate Request
    Backend-->>API: { access_token, refresh_token }
    API-->>Redux: Dispatch loginSuccess (Persist)
    Redux-->>Component: Update Auth State
    Component-->>User: Redirect to Dashboard

    Note over User,Backend: 2. Core Data Operation (REST)
    User->>Component: Access Domain Views (e.g. Assets)
    Component->>API: GET Request (Bearer Token)
    API->>Backend: Fetch Data
    Backend-->>API: Return JSON Response
    API-->>Redux: Deduplicate & Cache Data
    Redux-->>Component: Bind via Custom Hooks
    Component-->>User: Render Stateful UI

    Note over User,Backend: 3. Real-Time Pipeline Orchestration
    User->>Component: Trigger Security Scan
    Component->>Redux: Dispatch scanStarted(id)
    Redux->>WS: Open Scan Socket (Stage 1)
    WS->>Backend: Connect to /ws/scans/{id}
    Backend-->>WS: Stream Progress Updates
    WS-->>Redux: Update UI Progress State
    Backend-->>WS: COMPLETED + risk_id
    WS->>Redux: Dispatch riskStarted(id)
    
    Redux->>WS: Open Risk Socket (Stage 2)
    WS->>Backend: Connect to /ws/risk/{id}
    Backend-->>WS: COMPLETED + compliance_id
    WS->>Redux: Dispatch complianceStarted(id)

    Redux->>WS: Open Compliance Socket (Stage 3)
    WS->>Backend: Connect to /ws/compliance/{id}
    Backend-->>WS: COMPLETED
    WS->>Redux: Dispatch clearActiveIds()
    Redux-->>Component: Update UI (Pipeline Complete)
```

## 2. Architecture Layers

To keep the codebase maintainable and scalable, we organized the ARMOR frontend into a strict layered architecture. This separates our UI rendering from the state management, API communication, and routing logic.

### 2.1. Presentation Layer

This is where the user actually interacts with the application. We made sure to keep this layer completely "dumb" when it comes to business logic. our React components only care about rendering the UI and capturing user inputs. All the complex data fetching and state management are pushed down to custom hooks.

**Key Design Choices:**
- We organized the React pages and components by feature domains (like Dashboard, Assets, and Scans) rather than lumping all components into one folder.
- The components are completely stateless regarding backend data.
- We used modern UI primitives and utility classes to ensure the styling is consistent and accessible.

**Application Pages & UI Overview:**
Here is a breakdown of the core pages we built to handle the different features.

- **Login**: Handles user authentication.
  > `![Login Page UI](path/to/login-screenshot.png)`
- **Dashboard**: Gives a high-level summary of threat priorities, operational metrics, and overall compliance.
  > `![Dashboard UI](path/to/dashboard-screenshot.png)`
- **Assets**: Shows the assets inventory discovered during our scans.
  > `![Assets Page UI](path/to/assets-screenshot.png)`
- **Asset Details**: Dives deeper into a specific asset, showing its open ports, running services, and vulnerabilities discovered.
  > `![Asset Details UI](path/to/asset-details-screenshot.png)`
- **Scans**: Maintains scans history.
  > `![Scans Page UI](path/to/scans-screenshot.png)`
- **Vulnerabilities**: A dedicated view to track discovered flaws.
  > `![Vulnerabilities Page UI](path/to/vulnerabilities-screenshot.png)`
- **Compliance Violations**: Indicates exactly which assets are failing our framework checks.
  > `![Compliance Violations UI](path/to/compliance-violations-screenshot.png)`
- **Compliance Results**: The detailed reports breaking down specific control checks and their pass/fail status.
  > `![Compliance Results UI](path/to/compliance-results-screenshot.png)`
- **Feed Management**: Integrate external threat data like the NVD, EPSS, and CISA KEV feeds.
  > `![Feed Management UI](path/to/feed-management-screenshot.png)`
- **Users**: An admin-only panel to manage user access and roles.
  > `![Users Page UI](path/to/users-screenshot.png)`
- **Settings**: Profile management and organizational settings.
  > `![Settings Page UI](path/to/settings-screenshot.png)`

---

### 2.2. State Management Layer

We needed a reliable way to keep track of what's happening on the client side, so we used Redux Toolkit as our centralized source of truth. It holds both temporary UI states and persistent session data, which means our users don't have to wait for redundant network requests as they navigate around.

**How We Handle State:**
- We use Redux Toolkit to make state transitions predictable and easy to debug.
- The store manages our JWT tokens, active scan session IDs, and global UI contexts.
- **Persistence:** We save critical slices of state (like `auth`, `activeIds`, and `scanSession`) directly to the browser's local storage. If a user accidentally refreshes the page mid-scan, the frontend immediately picks up right where it left off.

---

### 2.3. API & Communication Layer

This layer handles all the talking between the frontend and our Django backend. By abstracting the network complexity away from the UI, we created a clean interface for both standard REST calls and our real-time WebSocket streams.

**Handling REST APIs:**
We rely on RTK Query for our standard API interactions because it gives us automatic request deduplication and caching out of the box. 

**Real-Time Pipeline & WebSockets:**
Our backend operates in three distinct stages: Network Scan → Risk Assessment → Compliance Inspection. To orchestrate this smoothly on the frontend, we wrote custom Redux middleware to handle isolated WebSocket connections.
- When a scan starts, the middleware connects to the first WebSocket. 
- Once the backend finishes a stage, it sends a `COMPLETED` payload along with the UUID for the *next* stage. 
- Our frontend catches that ID, automatically drops the old socket, and connects to the next stage's socket.

---

### 2.4. Routing & Access Control Layer

Finally, we have the routing layer, which acts as the security bouncer for the client side. We use React Router to govern navigation and make sure users can't access pages they aren't supposed to see.

**How We Enforce Security:**
- We wrap restricted routes in a `ProtectedRoute` component. 
- **Authentication Check:** The router checks if there's a valid session token. If not, you get bounced to `/login`.
- **Authorization Check:** If you are logged in, we use a utility function (`hasAnyRole()`) to check your role against the page's required permissions.

**Our Role Hierarchy:**
- **admin**: Has the keys to the kingdom. Full access, including user and feed management.
- **risk_analyzer**: Can execute scans and view the results (assets, vulnerabilities, risk assessments) as well as manage feeds.
- **risk_monitor**: A read-only role. They can view dashboards and results, but they can't trigger new scans or change settings.
