# ARMOR Frontend - Use Case Diagram

This diagram maps out the primary user interactions with the ARMOR frontend, categorized by their distinct role-based access levels (RBAC). It follows strict UML software engineering standards by defining actors, actor generalization (inheritance), and `<<include>>` / `<<extend>>` relationships.

<div align="center">

```mermaid
%%{init: {'flowchart': {'htmlLabels': true, 'curve': 'linear', 'nodeSpacing': 50, 'rankSpacing': 100, 'fontSize': 14, 'primaryFontSize': 14, 'padding': 25}}}%%
flowchart LR
    %% Primary Actors (Right)
    subgraph Actors [ ]
        Admin(((Admin)))
        Analyzer(((Risk Analyzer)))
        Monitor(((Risk Monitor)))

        %% Actor Generalization (Inheritance)
        %% Admin inherits all Analyzer capabilities
        %% Analyzer inherits all Monitor capabilities
        Admin -.->|inherits| Analyzer
        Analyzer -.->|inherits| Monitor
    end

    %% System Boundary
    subgraph ARMOR [ARMOR Platform]
        direction TB
        
        Login([Login & Authenticate])
        
        ManageUsers([Manage Users & Roles])
        TriggerScan([Trigger Central Scan Pipeline])
        SyncFeeds([Sync NVD, EPSS, & KEV Feeds])
        
        ViewAssets([View Network Assets])
        ViewRisks([Review Vulnerabilities & Risks])
        ViewComp([Review Compliance Results])
        
        ExportComp([Export Compliance Evidence])
        QueryRAG([Query AI Remediation Assistant])
    end

    %% Base Permissions (Risk Monitor - Read Only)
    Monitor --> Login
    Monitor --> ViewAssets
    Monitor --> ViewRisks
    Monitor --> ViewComp

    %% Elevated Permissions (Risk Analyzer)
    %% Inherits Monitor permissions + adds execution capabilities
    Analyzer --> TriggerScan
    Analyzer --> SyncFeeds
    
    %% Admin Permissions
    %% Inherits Analyzer + Monitor permissions + adds user management
    Admin --> ManageUsers

    %% UML Include Relationships
    %% Secure operations require active authentication
    ManageUsers -.->|&lt;&lt;include&gt;&gt;| Login
    TriggerScan -.->|&lt;&lt;include&gt;&gt;| Login
    SyncFeeds -.->|&lt;&lt;include&gt;&gt;| Login
    
    %% UML Extend Relationships
    %% Optional capabilities branched from base use cases
    ExportComp -.->|&lt;&lt;extend&gt;&gt;| ViewComp
    QueryRAG -.->|&lt;&lt;extend&gt;&gt;| ViewRisks
    QueryRAG -.->|&lt;&lt;extend&gt;&gt;| ViewComp

    %% Styling
    classDef actor fill:#1f2937,stroke:#0f172a,color:#f9fafb,stroke-width:2px
    classDef usecase fill:#2d3748,stroke:#1a202c,color:#f9fafb,stroke-width:2px
    
    class Admin,Analyzer,Monitor actor
    class Login,ManageUsers,TriggerScan,SyncFeeds,ViewAssets,ViewRisks,ViewComp,ExportComp,QueryRAG usecase
    
    style ARMOR fill:transparent,stroke:#374151,stroke-width:2px,color:#f9fafb,stroke-dasharray: 4 4
    style Actors fill:transparent,stroke:none,color:transparent
```

</div>
