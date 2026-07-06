```mermaid
flowchart TD

    subgraph DATA
        E["Retrieve info (cache or TMDB)"]
        G[Cache data]
    end

    subgraph SERVER
        B[Server receives question]
        C[Process request]
        D[Retrieve data]
        F[Process response]
        H[Package question for client]
    end

    subgraph CLIENT
        A[Client requests question]
        I[Client receives question]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -.-> G
    F --> H
    H --> I

```