Synthesis and the patchers it runs have a lot of versioning concepts to consider.  These are important for determining which code will be run and how when making your patches.  This wiki outlines the different concepts.

# UI Version
Synthesis itself has an exe that is the GUI that you interact with.  The version the UI is running is what is listed at the top right of the window.

![](https://i.imgur.com/iIttCQ7.png)

This picture shows a UI that is `0.21.2`

## What UI Version to Choose
The UI should usually always be the newest stable version available.  Only in rare circumstances might you want to downgrade it if some bug was encountered, and a hotfix hadn't been released yet.

# Patcher Library Version Controls
## Mutagen and Synthesis Libraries
In addition to the UI you're familiar with, `Mutagen` and `Synthesis` are also code libraries that patchers use to develop their logic
- `Mutagen` library that allows mods to read and write `esp` files and other similar tasks
- `Synthesis` library that helps bootstrap a project to easily hook into the UI and be runnable by users.

Depending on which version of `Mutagen` and `Synthesis` a patcher uses in its code, it might contain certain fixes/improvements/features.

## Controlling a Patcher's Library Versions
As a user, each patcher in Synthesis' UI comes with controls to modify what versions of the libraries a patcher will be run with.  For example, you could set it to run with the same versions the patcher was coded with.  Or you could choose to "upgrade" the patcher to use the newest versions in order to get the latest fixes and speed improvements.

![](https://i.imgur.com/UjVo97u.png)

### Match
Each patcher is coded at a certain point in time.  They list whatever version they want to work with when they develop their patcher.  These listed versions are what Synthesis refers to as `Match` versions.  As time progresses, this listed version might become "old" as newer versions of `Mutagen` or `Synthesis` get released.

By setting a patcher to "Match", you are telling it to use the same versions of the libraries as it was coded with.  This will be the most "compatible", but might miss out on some necessary bugfixes.

### Manual
This setting allows you to control the versioning to be used explicitly by typing in the desired version by hand. 

