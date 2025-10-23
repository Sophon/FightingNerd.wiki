```mermaid
---
title: Client-feature architecture
---
graph TB
    discordBot[Discord Bot]
    
    subgraph "Wrapper interface"
        registeredFeature[RegisteredFeature<br/>+ commands<br/>+ serviceInfo]
    end
    
    subgraph "Features"
        glossaryInfil[feat/GlossaryInfil]
        wikiWavu[feat/WikiWavu]
        yourService[feat/YourService]
    end
    
    subgraph "Sources"
        apiGlossary[Glossary API]
        apiWavu[Wavu API]
        apiYour[Your API]
    end
    
    discordBot <-->|n:n| registeredFeature
    
    glossaryInfil -.->|implements| registeredFeature
    wikiWavu -.->|implements| registeredFeature
    yourService -.->|implements| registeredFeature
    
    glossaryInfil -->|pulls data| apiGlossary
    wikiWavu -->|pulls data| apiWavu
    yourService -->|pulls data| apiYour
    
    style discordBot fill:#3B82F6,stroke:#2563EB,color:#fff
    style registeredFeature fill:#F59E0B,stroke:#D97706,color:#fff
    style glossaryInfil fill:#10B981,stroke:#059669,color:#fff
    style wikiWavu fill:#10B981,stroke:#059669,color:#fff
    style yourService fill:#6B7280,stroke:#4B5563,color:#fff,stroke-dasharray: 5 5
    style apiGlossary fill:#8B5CF6,stroke:#7C3AED,color:#fff
    style apiWavu fill:#8B5CF6,stroke:#7C3AED,color:#fff
    style apiYour fill:#6B7280,stroke:#4B5563,color:#fff,stroke-dasharray: 5 5
```

1. `feature/`
   1. create the new module and its corresponding functionalities
   2. in `build.gradle.kts` I **recommend** adding the `core` module dependency - `implementation(project(":core"))`
   3. create a `Koin` module and add your classes
2. `relevantClient/`
   1. `relevantClientModule.kt` - add your feature's `Koin` modules to the `modules()`
   2. `/usecase/` - add usecases that call your feature functionalities
   3. `/featureRegistry/` - register the module
      1. `/CommandRegistry.kt` - add your commands<sup>1</sup>
      2. create a new class that implements the `RegisteredFeature` wrapper interface
   4. add your wrapper class to `features: List<RegisteredFeature>`

___
<sup>1</sup> This architecture is for the Discord bot. Other end clients might have different architecture
