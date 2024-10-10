# Nexus Integration
Typically mods are uploaded straight to the Nexus.  However, Synthesis mods are code, which the Nexus isn't as suited for.  Places like GitHub are better homes for Synthesis patchers, as they come with all the tooling that coding developers rely on:
- Git based historical tracking
- Branches for experimental versions
- Easily browsable source code
- Ability for others to contribute fixes/upgrades as Pull Requests

Additionally, the Synthesis system leverages these [Git Patchers](https://github.com/Mutagen-Modding/Synthesis/wiki/Git-Repository) to fulfill many other features:
- Automatic listing in the Synthesis search systems
- Automatic upgrades over time via the [Versioning System](https://github.com/Mutagen-Modding/Synthesis/wiki/Versioning), which reduces the need for maintenance on your end.

As such, it is highly recommended that your Synthesis Patcher finds a home on some Git based site like GitHub.

However, you can still have a page on the Nexus.  It just won't be where you upload the raw source code to.

## Create a .Synth File
`.synth` files are small files that inform the Synthesis UI of where the source code is listed.   They also serve as a raw file that can be uploaded to places like the Nexus in place of the raw source code.

To create a .synth file, simply create a text file with the repository url and project location as demonstrated below. Then make sure to save your file as `[patcher_name].synth`. This will create a shortcut that will add your patcher to Synthesis. 

`{
  "AddGitPatcher": {
    "Url": "https://github.com/[Project-Path]",
    "SelectedProject": "[Directory]\\[Project].csproj"
  }
}`

This file can then be uploaded to places like the Nexus to create a page and get downloads, without needing to actually host the raw source code there.