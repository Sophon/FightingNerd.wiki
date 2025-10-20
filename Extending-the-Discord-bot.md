## Architecture Diagram
```mermaid
graph TB
    discordBot[Discord Bot]
    
    subgraph Interface
        registeredService[RegisteredService<br/>+ commands<br/>+ serviceInfo]
    end
    
    subgraph Implementations
        glossaryInfil[feat/GlossaryInfil]
        wikiWavu[feat/WikiWavu]
        yourService[feat/YourService]
    end
    
    subgraph "Data Layer"
        apiGlossary[Glossary API]
        apiWavu[Wavu API]
        apiYour[Your API]
    end
    
    discordBot <-->|n:n| registeredService
    
    glossaryInfil -.->|implements| registeredService
    wikiWavu -.->|implements| registeredService
    yourService -.->|implements| registeredService
    
    glossaryInfil -->|pulls data| apiGlossary
    wikiWavu -->|pulls data| apiWavu
    yourService -->|pulls data| apiYour
    
    style discordBot fill:#3B82F6,stroke:#2563EB,color:#fff
    style registeredService fill:#F59E0B,stroke:#D97706,color:#fff
    style glossaryInfil fill:#10B981,stroke:#059669,color:#fff
    style wikiWavu fill:#10B981,stroke:#059669,color:#fff
    style yourService fill:#6B7280,stroke:#4B5563,color:#fff,stroke-dasharray: 5 5
    style apiGlossary fill:#8B5CF6,stroke:#7C3AED,color:#fff
    style apiWavu fill:#8B5CF6,stroke:#7C3AED,color:#fff
    style apiYour fill:#6B7280,stroke:#4B5563,color:#fff,stroke-dasharray: 5 5
```

How to create a new feature:
1. create a new module in `feat/`
   1. create the `client`
   2. `model`, `data`, `usecase`, `error` - whatever you need
   3. DI - create a `Koin` module
2. connect the module to the `bot`
   1. DI - add your `newModule` to `modules()` inside `dcBotModule.kt`
   2. usecase - create necessary usecases to communicate your `client`
   3. command - add your command(s) to `Command` in `serviceRegistry/`
   4. `RegisteredService` - create a wrapper `NewService: RegisteredService` in `serviceRegistry/`
   5. Discord bot - add your `NewService` to the bot in `services: List<RegisteredService>`