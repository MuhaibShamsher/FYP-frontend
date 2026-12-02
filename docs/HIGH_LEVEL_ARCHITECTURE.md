**High-Level System Architecture:**

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear', 'nodeSpacing': 50, 'rankSpacing': 50, 'fontSize': 14, 'primaryFontSize': 14, 'padding': 10}}}%%
flowchart TB
    User([Security Analyst])

    subgraph Frontend [Frontend Application]
        direction TB
        UI[React Presentation Layer]
        Store[Redux State Management]
        API[RTK Query API Layer]
        WS[WebSocket Middleware]

        UI <--> Store
        UI <--> API
        Store <--> WS
    end

    subgraph Backend [Backend Services]
        direction TB
        REST[Django REST Framework]
        Channels[Django Channels]
        Workers[Celery Pipeline Orchestration]

        REST <--> Workers
        Channels <--> Workers
    end

    subgraph Data [Data & Infrastructure]
        direction TB
        PG[(PostgreSQL Database)]
        Redis[(Redis Message Broker)]
    end

    %% External dependencies
    Feeds[External Threat Feeds <br> NVD, EPSS, KEV]

    %% Interactions
    User -->|Interacts via Browser| UI

    API <-->|HTTPS / REST| REST
    WS <-->|WSS / Real-time| Channels

    REST <-->|Read / Write| PG
    Workers <-->|Read / Write| PG

    Channels <-->|Pub / Sub| Redis
    Workers <-->|Task Queue| Redis

    Workers -->|Polls Data| Feeds

    %% Styling
    classDef user fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef frontend fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef backend fill:#374151,stroke:#1f2937,color:#f9fafb,stroke-width:2px
    classDef data fill:#4b5563,stroke:#2d3748,color:#f9fafb,stroke-width:2px
    classDef ext fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px,stroke-dasharray: 4 4

    class User user
    class UI,Store,API,WS frontend
    class REST,Channels,Workers backend
    class PG,Redis data
    class Feeds ext

    style Frontend fill:transparent,stroke:#2d3748,stroke-width:2px,color:#f9fafb,stroke-dasharray: 4 4
    style Backend fill:transparent,stroke:#374151,stroke-width:2px,color:#f9fafb,stroke-dasharray: 4 4
    style Data fill:transparent,stroke:#4b5563,stroke-width:2px,color:#f9fafb,stroke-dasharray: 4 4

    linkStyle default stroke-width:1px,stroke:#64748b
```

</div>
