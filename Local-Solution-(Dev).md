# Local Solution Patcher
**This is the recommended patcher type for developers**

![](https://i.imgur.com/FUGCqsN.png)

## Goals and Reasons to Choose
This type latches on to a local C# project which is compiled and run as a patcher.  It is geared towards enabling patcher development.
- Can create new patcher Solutions/Projects or latch on to existing projects
   - Generated solutions come with a lot of initial settings configured for you, such as Nullability errors.
- Code can be developed in an IDE on the side, but run from within Synthesis as part of a larger patcher pipeline. 
- Meta information tooling is offered to customize the patcher's information such as descriptions/nicknames/visibility in the patcher browser

## Required Input
The basic input required is:
- Path to a solution
- A dropdown of related projects will populate, of which one should be chosen.

## New Patcher Wizard


## Patcher Browser Compatibility

Synthesis supports an automatically populated [patcher browser](https://github.com/Noggog/Synthesis/wiki/Git-Repository#patcher-browser).  In order to be found/listed there are a few requirements:
- Part of a git repository uploaded to GitHub.com
- Solution is top level
- At least one patcher project which imports the `Mutagen.Bethesda.Synthesis` NuGet package
- (Optional) Patcher meta json file specifying description and other information

The Local Solution patcher wizard will create an automatically compatible setup **EXCEPT** the first step of creating and uploading to GitHub.  This responsibility is on the patcher developer to create their Github presence.

**NOTE:** 
It is possible to have a single solution with several patcher projects underneath.  Whether you prefer a separate solution and repository per patcher, or one large repository with several patchers is up to personal preference.