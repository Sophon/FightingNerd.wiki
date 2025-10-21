1. `feature/relevantModule/` - add the new function in the interface and implement it
2. `relevantClient/usecase` - create a new usecase that calls the new function
2. `relevantClient/featureRegistry/` - register the command
   1. `featureRegistry/Command` - add your command
   2. `featureRegistry/RelevantFeature`
      1. `slashCommands: List<SlashCommand>` - add a new `SlashCommand` for your command 
      2. `execute()` - add your command into the `when` block and call the new usecase