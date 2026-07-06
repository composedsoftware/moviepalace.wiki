```mermaid
flowchart LR
    subgraph CLIENT
        direction TB
        A[Client requests question]
        I[Client receives question]
    end

    subgraph SERVER
        direction TB
        B[Server receives question]
        C[Process request]
        D[Retrieve data]
        F[Process response]
        H[Package question for client]
    end

    subgraph DATA
        direction TB
        E["Retrieve info (cache or TMDB)"]
        G[Cache data]
    end

    CLIENT --> SERVER
    SERVER --> DATA

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -.-> G
    F --> H
    H --> I
```