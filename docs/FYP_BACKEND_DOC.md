# FYP Documentation

## System Design & Architecture

This chapter explains the ARMOR backend's architecture. The system begins with authentication and then moves through asset discovery, risk assessment, compliance inspection, and RAG-based explanation.

### 1. Authentication Module

The authentication module is responsible for controlling access to the ARMOR platform. It uses a role-based permissions to separate administrators, risk analyzers, and risk monitors.

This module supports user registration, login, logout, password change, and password reset functionalities with email integration. It also records user activity for important events such as login attempts, which helps maintain basic audit visibility.

In the system architecture, authentication acts as the first security layer. Only authorized users can access the scanning, risk analysis, and compliance functions of the platform.

Key points:

- Custom user model based on email authentication
- Role-based access control for admin, risk analyzer, and risk monitor users
- Login, logout, password change, and password reset flows
- Activity logging for authentication-related events
- Access control for the rest of the ARMOR pipeline

Diagram (authentication):

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear', 'nodeSpacing': 60, 'rankSpacing': 100, 'fontSize': 16, 'primaryFontSize': 16, 'padding': 40}}}%%
flowchart LR
    classDef user fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef api fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef db fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px

    User["User / Client"]:::user
    API["Auth API"]:::api
    AuthDB[("Auth Database")]:::db
    TokenClient["Token Issued"]:::user

    User -->|1. login| API
    API -->|2. validate| AuthDB
    AuthDB -->|3. success| API
    API -->|4. issue token| TokenClient
```

</div>

### 2. Asset Management Module

The asset management module is the discovery layer of ARMOR. It scans a target IP range, identifies active hosts, and collects details such as open ports, services, operating system information, and device classification.

The scanning process is asynchronous. The system first discovers live hosts, then scans each host in parallel, and finally stores the results as Scan, Asset, and Port records. This design improves performance and keeps the pipeline scalable for larger networks.

Asset management provides the foundation for later stages of the platform. The risk assessment module uses these discovered assets to compute exposure, and the compliance module uses the same asset data as evidence for control evaluation.

Key points:

- Nmap-based host discovery and port scanning
- Parallel worker execution for individual hosts
- Storage of Scan, Asset, and Port data in the database
- Device and service enrichment for better asset visibility
- Core data source for risk assessment and compliance inspection

Diagram (asset management):

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear', 'nodeSpacing': 60, 'rankSpacing': 100, 'fontSize': 16, 'primaryFontSize': 16, 'padding': 40}}}%%
flowchart TB
    classDef start fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef orchestrator fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef worker fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px
    classDef finalizer fill:#4b5563,stroke:#2d3748,color:#f9fafb,stroke-width:2px
    classDef db fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef redis fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef ws fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px

    Start((" Start Stage 1 ")):::start
    Start --> Orch["Orchestrator<br/>perform_network_scan"]:::orchestrator

    Orch -->|1. Initialize| Redis["Scan Redis<br/>Buffer"]:::redis
    Orch -->|2. Dispatch| Workers["Workers<br/>scan_single_host<br/>N Parallel"]:::worker

    Workers -->|Store| Redis
    Workers -->|Progress| WS((" WebSocket<br/>Telemetry ")):::ws
    Workers -->|Complete| Fin["Finalizer<br/>finalize_scan"]:::finalizer

    Redis -->|All Results| Fin
    Fin -->|Bulk Create| DB[("PostgreSQL")]:::db
```

</div>

### 3. Vulnerability Intelligence Module

The vulnerability intelligence part keeps ARMOR aligned with official threat sources and stores the data locally for later use.

Overview:

- Syncs NVD, EPSS, and CISA KEV from official sources
- Runs on a schedule and can also be triggered manually
- Tracks each run through feed history and status data
- Uses locks to avoid duplicate updates

Flow:

- NVD updates vulnerability records and matching metadata
- EPSS updates exploitability scores
- CISA KEV updates known-exploited entries
- Local data is reused by risk scoring and prioritization

Why it matters:

- Keeps vulnerability data current
- Improves matching and scoring with fresh intelligence
- Provides traceable history for each feed run

Diagram (vulnerability intelligence):

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear', 'nodeSpacing': 60, 'rankSpacing': 100, 'fontSize': 16, 'primaryFontSize': 16, 'padding': 40}}}%%
flowchart TB
    classDef ext fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef sync fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px
    classDef db fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef consumer fill:#4b5563,stroke:#2d3748,color:#f9fafb,stroke-width:2px

    NVD["Official<br/>NVD Feed"]:::ext
    EPSS["EPSS<br/>Feed"]:::ext
    KEV["CISA<br/>KEV Feed"]:::ext

    NVD -->|scheduled sync| Sync["NVD<br/>Sync Task"]:::sync
    EPSS -->|daily sync| SyncEPSS["EPSS<br/>Sync Task"]:::sync
    KEV -->|full sync| SyncKEV["KEV<br/>Sync Task"]:::sync

    Sync -->|upsert| LocalDB[("Vuln<br/>Mirror DB")]:::db
    SyncEPSS -->|upsert| LocalDB
    SyncKEV -->|upsert| LocalDB

    LocalDB -->|query| RiskEngine["Risk<br/>Assessment"]:::consumer
```

</div>

### 4. Risk Assessment Module

The risk assessment part converts scan output into vulnerability findings and risk scores.

Overview:

- Uses NVD data to match scan details to known CVEs
- Uses rule-based checks to detect risky services and exposure patterns that may not map to a CVE
- Combines CVSS, EPSS, KEV, and asset context to produce ARMOR risk scores
- Runs asynchronously to handle multiple assets in parallel

Flow:

- Input: asset, port, and service data from scan results
- Processing: NVD-based matching, rule-based detection, scoring, aggregation
- Output: risk summaries, asset profiles, and vulnerability findings

Scoring:

- NVD-based findings use CVSS impact, exploitability, KEV status, and asset context
- Rule-based findings use severity and asset context when no CVE match is available
- Scores are aggregated from vulnerability level to asset level

Formula (concise):

- For an NVD-based finding:

  score*v = w_cvss * (CVSS / 10) + w*epss * EPSS + w*kev * KEV*flag + w_ctx * asset_context

  where:
  - CVSS is the canonical CVSS impact/base score (0–10)
  - EPSS is the exploitability probability (0–1)
  - KEV_flag is 1 if present in known-exploited feeds, otherwise 0
  - asset_context is a normalized asset criticality (0–1)
  - w_cvss + w_epss + w_kev + w_ctx = 1 (example weights: 0.35, 0.30, 0.20, 0.15)

- For a rule-based finding (no CVE):

  score*v = w_rule * base*severity + w_ctx * asset_context

  where base_severity is a mapped value (0–1) for rule severity and w_rule + w_ctx = 1.

Aggregation:

- asset_score = aggregate(score_v for all vulnerabilities on the asset). Typical aggregations: weighted mean, maximum, or an exposure-based combining formula. ARMOR uses an aggregation that emphasizes high scores when present (configurable in the system).

Async behavior:

- Background tasks process assets in parallel
- Redis stores intermediate results before final write
- Websocket updates provide live progress during execution

Why it matters:

- Identifies what is exploitable and most urgent
- Prioritizes remediation work

Diagram (risk assessment):

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear'}, 'flowchart': { 'nodeSpacing': 60, 'rankSpacing': 100 }}}%%
flowchart TB
    classDef start fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef orchestrator fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef worker fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px
    classDef finalizer fill:#4b5563,stroke:#2d3748,color:#f9fafb,stroke-width:2px
    classDef db fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef redis fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef ws fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px
    classDef ext fill:#4b5563,stroke:#2d3748,color:#f9fafb,stroke-width:2px

    Start((" Start Stage 2 ")):::start
    Start --> Orch["Orchestrator<br/>perform_risk_assessment"]:::orchestrator

    Orch -->|1. Fetch Assets| AssetsDB[("Assets DB")]:::db
    Orch -->|2. Initialize| Redis["Risk Redis<br/>Buffer"]:::redis
    Orch -->|3. Dispatch| Workers["Workers<br/>assess_single_asset<br/>N Parallel"]:::worker

    VulnDB[("Vuln<br/>Mirror DB")]:::ext

    Workers -->|Query| VulnDB
    Workers -->|Score & Store| Redis
    Workers -->|Progress| WS((" WebSocket<br/>Updates ")):::ws
    Workers -->|Complete| Fin["Finalizer<br/>finalize_risk_assessment"]:::finalizer

    Redis -->|All Profiles| Fin
    Fin -->|Bulk Create| AssetsDB
```

</div>

### 5. Compliance Inspection Module

The Compliance Inspection module converts scan and risk findings into control-level compliance results. It evaluates the environment against ISO 27001, CIS Controls, and NIST SP 800-53.

Overview:

- Maps evidence to framework controls
- Separates automatic, partial, and manual checks
- Produces control results, scores, and failing items
- Runs after risk assessment so it uses enriched evidence

Flow:

- Input: risk evidence, vulnerability findings, and open port data
- Processing: rule-based control evaluation
- Output: compliance results and framework summaries

Async behavior:

- Runs in the background as part of the pipeline
- Uses locking and retries to avoid duplicate execution
- Sends websocket progress updates during execution

Why it matters:

- Converts technical exposure into standards-based language
- Identifies gaps that need remediation or manual review
- Supports both summary and detailed reporting

Diagram (compliance inspection):

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear', 'nodeSpacing': 60, 'rankSpacing': 100, 'fontSize': 16, 'primaryFontSize': 16, 'padding': 40}}}%%
flowchart TB
    classDef start fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef orchestrator fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef engine fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px
    classDef db fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef ws fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px

    Start((" Start Stage 3 ")):::start
    Start --> Orch["Orchestrator<br/>run_compliance_engine"]:::orchestrator
    Orch -->|Initialize| Engine["Compliance<br/>Engine"]:::engine

    Engine -->|1. Fetch| ScanData["Scan Data"]:::db
    Engine -->|2. Fetch| RiskData["Risk Profiles"]:::db

    ScanData --> ProcessEngine["Process &<br/>Evaluate Rules"]:::engine
    RiskData --> ProcessEngine

    ProcessEngine -->|3. Generate| Results["Compliance<br/>Results"]:::db
    Results -->|4. Store| DB[("PostgreSQL")]:::db

    Orch -->|Completion Event| WS((" WebSocket<br/>Notify ")):::ws
```

</div>

### 6. Shared Pipeline Module

The Shared module is the control layer of ARMOR. It keeps the full workflow in sequence and makes sure each part starts only after the previous one finishes.

Overview:

- Starts the pipeline in a fixed order: discovery, risk review, then compliance check
- Keeps the three stages connected as one end-to-end process
- Lets approved users launch a run and monitoring users view the latest result set
- Links module-level workers to the overall assessment flow

In practice, Asset Management identifies what is present, Risk Assessment ranks what matters, and Compliance Inspection checks the findings against security standards. The Shared module links these stages into one workflow and provides a consolidated view of the latest scan, risk, and compliance outputs.

Flow:

- Each stage runs in the background through dedicated workers
- Polling checks confirm completion before the next stage begins
- The workflow advances without blocking the system
- All three modules stay coordinated through asynchronous processing

Live updates:

- Websocket channels send progress while the run is active
- The interface receives stage changes as the pipeline moves forward
- Users can follow scan, risk, and compliance progress without refreshing the page
- Results appear in real time as each module completes

Why it matters:

- Turns separate jobs into one controlled workflow
- Improves visibility during long-running assessments
- Reduces confusion when several tasks run at once
- Makes the full security process more reliable and easier to monitor

Diagram (high-level pipeline):

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear', 'nodeSpacing': 60, 'rankSpacing': 100, 'fontSize': 16, 'primaryFontSize': 16, 'padding': 40}}}%%
flowchart TD
    classDef client fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef api fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px
    classDef shared fill:#4b5563,stroke:#2d3748,color:#f9fafb,stroke-width:2px
    classDef waiter fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef stage fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef db fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px

    Client["Frontend"]:::client -->|POST /scan| API["Shared<br/>API"]:::api
    API -->|1. Dispatch| Orchestrator["Central<br/>Orchestrator"]:::shared

    Orchestrator -->|2. Start| Stage1["Stage 1<br/>Network Scan"]:::stage
    Orchestrator -->|3. Deploy| Waiter1{"Polling<br/>Waiter 1"}:::waiter

    Stage1 -->|Progress| DB[("PostgreSQL")]:::db
    Waiter1 -->|Check Status| DB

    Waiter1 -->|Status=DONE| Stage2["Stage 2<br/>Risk Assessment"]:::stage
    Waiter1 -->|4. Deploy| Waiter2{"Polling<br/>Waiter 2"}:::waiter

    Stage2 -->|Progress| DB
    Waiter2 -->|Check Status| DB

    Waiter2 -->|Status=DONE| Stage3["Stage 3<br/>Compliance"]:::stage
    Stage3 -->|Complete| DB
```

</div>

### 7. RAG Module (Retrieval-Augmented Generation)

The RAG module turns technical findings into short explanations for priority, remediation, and compliance reporting. It summarizes the results produced by the risk and compliance modules.

Overview:

- Uses vulnerability findings, compliance findings, and indexed knowledge content
- Retrieves relevant context and generates a response
- Applies basic safety checks before storing the result
- Reuses cached responses when possible

Outputs:

- priority explanation for vulnerabilities that need attention first
- remediation guidance for fixing issues in a practical order
- compliance explanation for controls that failed or need review

Why it matters:

- Helps non-technical users understand what to patch or adjust first
- Supports reporting and follow-up decisions
- Reduces repeated generation through caching
- Acts as the explanation layer for dashboards and reports

Diagram (RAG):

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear', 'nodeSpacing': 60, 'rankSpacing': 100, 'fontSize': 16, 'primaryFontSize': 16, 'padding': 40}}}%%
flowchart LR
    classDef input fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef retriever fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef generator fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px
    classDef guardrails fill:#4b5563,stroke:#2d3748,color:#f9fafb,stroke-width:2px
    classDef output fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px

    Input[(" Vuln &<br/>Compliance<br/>Findings ")]:::input
    Retriever["Retriever"]:::retriever
    Generator["Generator<br/>& LLM"]:::generator
    Guardrails["Validation &<br/>Guardrails"]:::guardrails
    Store[(" Response<br/>Store ")]:::output
    Frontend["Dashboard &<br/>Frontend"]:::output

    Input -->|1. Query| Retriever
    Retriever -->|2. Context| Generator
    Generator -->|3. Generate| Guardrails
    Guardrails -->|4. Valid| Store
    Store -->|5. Serve| Frontend
```

</div>
