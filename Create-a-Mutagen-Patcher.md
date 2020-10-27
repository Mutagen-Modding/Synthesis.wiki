## Install IDE
**Be sure to install an [IDE](https://visualstudio.microsoft.com/vs/community/) for C# development!** You will also need the [DotNet SDK](https://dotnet.microsoft.com/download), but this should come with the IDE.

## Solution Patcher
Synthesis provides bootstrapping functionality to get new Mutagen patchers off the ground fairly easily.

These systems can be found by creating a new [Local Solution patcher](https://github.com/Noggog/Synthesis/wiki/Local-Solution-%28Dev%29), which is the preferred patcher type for developers.

![](https://i.imgur.com/06H1CRa.png)

There is a few options available when creating a new Solution Patcher:
- New Solution and Project (for brand new setups)
- New Project (for adding another patcher to an existing repository)
- Existing (latch on to an existing setup)

When creating a new patcher, Synthesis will construct and set up several default settings/files:
- Creates a solution
- Creates a project, with both Synthesis and Mutagen imported
- Creates a default main method, which is hooked into the standard Synthesis pipeline.
- Enables [nullability compiler features](https://github.com/Noggog/Mutagen/wiki/Classes%2C-Interfaces%2C-and-Record-Presence#nullability-to-indicate-record-presence), which are very important when utilizing Mutagen
- Default gitignore
- Hides/upgrades some specific error types

## Initial Customization
### 

