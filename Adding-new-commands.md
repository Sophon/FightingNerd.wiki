```mermaid
---
title: Commands architecture
---
classDiagram
    class DiscordBot {
    }
    
    class RegisteredFeatureWavu {
        <<interface>>
        +command1() --> Function1
        +command2() --> Function2
        +command3() --> Function3
    }
    
    class WavuWiki {
    }
    
    class Function1 {
    }
    
    class Function2 {
    }
    
    class Function3 {
    }
    
    DiscordBot "1" --> "*" RegisteredFeatureWavu: uses
    
    WavuWiki ..|> RegisteredFeatureWavu: implements
    
    WavuWiki --> Function1
    WavuWiki --> Function2
    WavuWiki --> Function3
    
    style DiscordBot fill:#3B82F6,stroke:#2563EB,color:#fff
    style RegisteredFeatureWavu fill:#F59E0B,stroke:#D97706,color:#fff
    style WavuWiki fill:#10B981,stroke:#059669,color:#fff
    style Function1 fill:#A7F3D0,stroke:#10B981,color:#000
    style Function2 fill:#A7F3D0,stroke:#10B981,color:#000
    style Function3 fill:#A7F3D0,stroke:#10B981,color:#000
```

1. `feature/relevantModule/` - add the new function in the interface and implement it
2. `relevantClient/usecase` - create a new usecase that calls the new function
2. `relevantClient/featureRegistry/` - register the command
   1. `featureRegistry/Command` - add your command
   2. `featureRegistry/RelevantFeature`
      1. `slashCommands: List<SlashCommand>` - add a new `SlashCommand` for your command 
      2. `execute()` - add your command into the `when` block and call the new usecase
___

See [THIS](https://github.com/Sophon/Cornerman/commit/894e0d819c3e78a3fe74b1eb03b028d1879f8230) commit as an example.