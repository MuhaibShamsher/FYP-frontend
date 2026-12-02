# ARMOR - System Activity Diagram

This diagram illustrates the holistic end-to-end activity flow for the ARMOR platform, designed for software engineers to understand the complete system approach. It tracks the primary operational lifecycle: from triggering the central scan pipeline, reviewing risk telemetry, to utilizing the RAG Engine for AI-driven vulnerability explanation, prioritization, and remediation.

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear', 'nodeSpacing': 50, 'rankSpacing': 60, 'fontSize': 14, 'primaryFontSize': 14, 'padding': 20}}}%%
flowchart TD
    %% Swimlanes Definitions
    subgraph UI [React Frontend]
        Start(( ))
        Login([User Login])
        Action{Choose Action}
        
        %% Scan Branch
        Trig([Trigger New Scan])
        A9([Update Dashboard UI])
        
        %% RAG Branch
        SelectVuln([Request Vulnerability Data])
        ShowVuln([Display Vulnerability])
        NeedHelp{Need Remediation?}
        AskRAG([Ask AI for Remediation])
        ShowRAG([Display Prioritization & Fixes])
        
        %% Compliance Branch
        ReqComp([Request Audit Report])
        DownloadComp([Download Evidence])
        
        Stop((( )))
    end

    subgraph API [Django Backend & RAG Engine]
        Auth([Authenticate Session])
        
        %% Scan Branch
        StartScan([Enqueue Scan Task])
        A7([Broadcast WS Notification])
        
        %% RAG Branch
        GetVulns([Fetch Risk Data])
        RAGSearch([Vector Search Context])
        BuildPrompt([Build Contextual Prompt])
        
        %% Compliance Branch
        GetComp([Generate Framework Mappings])
        ExportComp([Format PDF/JSON Report])
    end

    subgraph Core [Celery Pipeline & Redis]
        W_Start([Consume Task])
        W_Scan([Run Network Scan])
        W_Feeds([Fetch Threat Intel])
    end

    subgraph Data [Datastores]
        PostgreSQL[(PostgreSQL)]
        PGVector[(PGVector)]
        Redis[(Redis Broker)]
    end

    subgraph Ext [External Services]
        Ext_NVD([NVD / EPSS Feeds])
        
        Ext_LLM([LLM API / OpenAI])
    end

    %% Activity Flow: Authentication
    Start --> Login
    Login --> Auth
    Auth --> Action
    
    %% ---------------------------------------------
    %% BRANCH 1: Central Scan Pipeline
    %% ---------------------------------------------
    Action -->|Scan Network| Trig
    Trig --> StartScan
    StartScan --> W_Start
    W_Start --> W_Scan
    W_Scan --> W_Feeds
    
    %% External Feed Call
    W_Feeds --> Ext_NVD
    Ext_NVD -->|Save Results| PostgreSQL
    
    %% Real-time Update via Redis
    PostgreSQL -->|Trigger Event| Redis
    Redis --> A7
    A7 -->|WebSocket Event| A9
    A9 --> Stop

    %% ---------------------------------------------
    %% BRANCH 2: Vulnerability Analysis & RAG
    %% ---------------------------------------------
    Action -->|Review Risks| SelectVuln
    SelectVuln --> GetVulns
    GetVulns -->|Query| PostgreSQL
    PostgreSQL -->|Return Data| ShowVuln
    
    %% Decision point for RAG
    ShowVuln --> NeedHelp
    NeedHelp -->|Understood| Stop
    NeedHelp -->|Need Explanation| AskRAG
    
    %% RAG Remediation & Explanation Flow
    AskRAG --> RAGSearch
    RAGSearch -->|Search| PGVector
    PGVector -->|Embeddings| BuildPrompt
    BuildPrompt -->|Context Query| Ext_LLM
    Ext_LLM -->|Stream Response| ShowRAG
    ShowRAG --> Stop

    %% ---------------------------------------------
    %% BRANCH 3: Compliance & Reporting
    %% ---------------------------------------------
    Action -->|Audit Compliance| ReqComp
    ReqComp --> GetComp
    GetComp -->|Query| PostgreSQL
    PostgreSQL -->|Return Mappings| ExportComp
    ExportComp --> DownloadComp
    DownloadComp --> Stop

    %% Styling to match ARMOR Slate Theme
    classDef startend fill:#0f172a,stroke:#f9fafb,color:#fff,stroke-width:2px
    classDef activity fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    classDef decision fill:#374151,stroke:#f9fafb,color:#f9fafb,stroke-width:2px
    classDef db fill:#4b5563,stroke:#2d3748,color:#f9fafb,stroke-width:2px
    
    class Start,Stop startend
    class Login,Trig,SelectVuln,ShowVuln,AskRAG,ShowRAG,ReqComp,DownloadComp,A9,Auth,StartScan,GetVulns,RAGSearch,BuildPrompt,GetComp,ExportComp,A7,W_Start,W_Scan,W_Feeds,Ext_NVD,Ext_LLM activity
    class Action,NeedHelp decision
    class PostgreSQL,PGVector,Redis db
    
    style UI fill:transparent,stroke:#374151,stroke-width:2px,stroke-dasharray: 4 4,color:#f9fafb
    style API fill:transparent,stroke:#374151,stroke-width:2px,stroke-dasharray: 4 4,color:#f9fafb
    style Data fill:transparent,stroke:#374151,stroke-width:2px,stroke-dasharray: 4 4,color:#f9fafb
    style Core fill:transparent,stroke:#374151,stroke-width:2px,stroke-dasharray: 4 4,color:#f9fafb
    style Ext fill:transparent,stroke:#374151,stroke-width:2px,stroke-dasharray: 4 4,color:#f9fafb
    
    linkStyle default stroke-width:1.5px,stroke:#64748b
```

</div>
