There are several patcher types you can choose.  This section will go over each and their different goals and specifics.

# Git Repository Patcher
This type latches on to a patcher whos code is accessible via a Git Repository address (usually hosted on something like Github.com).  **It will clone the code and build the exe to run locally on your machine**.  It only supports Mutagen-based projects.

## Goals and Reasons to Choose
Because it builds code on your machine, it has a few upsides:
- Can automatically update to the latest version of a patcher's code.
- Can artificially update a patcher to the latest version of Mutagen/Synthesis to grab bugfixes/optimizations.
- Does not require a patcher author to explicitly create and publish an exe to be runnable.

## Required Input
- Address of the git repository
- Project within the repository to use (a repository could have multiple patchers, for example)

Alternatively, you can make use of the "Browse" feature, which lists a whole load of patchers that were automatically located on Github.  This will fill in all the above details for you, and add the patcher.

## Versioning
Git Repository Patchers have the unique capability of being able to control what code you want to use for a patcher.
### Patcher Version

### Mutagen/Synthesis Code

# External Program Patcher

# Local Solution Patcher

# Code Snippet Patcher
