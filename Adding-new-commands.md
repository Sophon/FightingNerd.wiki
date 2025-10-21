1. `feature/relevantModule/` - add the new function in the interface and implement it
2. `relevantClient/usecase` - create a new usecase that calls the new function
2. `relevantClient/featureRegistry/` - register the command
   1. `featureRegistry/Command` - add your command
   2. `featureRegistry/RelevantFeature`
      1. `slashCommands: List<SlashCommand>` - add a new `SlashCommand` for your command 
      2. `execute()` - add your command into the `when` block and call the new usecase
___

See [THIS](https://github.com/Sophon/Cornerman/commit/894e0d819c3e78a3fe74b1eb03b028d1879f8230) commit as an example.