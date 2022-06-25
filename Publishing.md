Once you have a patcher that you want to share with the world, there are a few options:

# Upload to Github
Uploading to Github is the preferred route for publishing a patcher.
- Easy versioning via [tags](https://github.com/Mutagen-Modding/Synthesis/wiki/Publishing-a-Patcher#versioned-tags-to-mark-releases)
- Easy exposure of "experimental" versions to willing users via [branches](https://github.com/Mutagen-Modding/Synthesis/wiki/Publishing-a-Patcher#branches)
- Gives your end users ability to [upgrade to newer Mutagen/Synthesis versions](https://github.com/Mutagen-Modding/Synthesis/wiki/Git-Repository#mutagensynthesis-version) without bugging you
- Will hook in to [systems](https://github.com/Mutagen-Modding/Synthesis/issues/42) to improve overall patching speed, that will be developed in the future
- Source code is viewable, and people can help improve it with PRs

## Some Resources
If you're new to Git, don't worry.  This wiki page should go over the gritty details you specifically need to get up and running.

If you want to learn more about Git in general, though, there are a lot of [resources online](https://www.gitkraken.com/learn/git/tutorials).

## How to Upload
- Create a Github Account
- Find your preferred Git tool
- Create a Local Git Repository
- Commit your code
- Upload

### Create a GitHub Account
Sign up for a [GitHub](https://github.com/) account if you haven't already.  It's free.

### Find your preferred Git tool
For the purpose of this tutorial, [GitKraken](https://www.gitkraken.com/) will be the git client of choice.  There are a lot of options to choose from.

[![](https://i.imgur.com/WeQBcxe.png)](https://www.gitkraken.com/)

### Create a Local Git Repository
Using the GUI, create a local repository on the Solution folder.

![](https://i.imgur.com/0dLc9t6.gif)

### Commit your code
Git is essentially a code saving tool, with the ability to easily see changes and teleport to any saved state in the past.  There are a lot of tutorials on the internet, so this wiki will not go over all the basics besides the absolute essentials.

To save your code, you will want to make a commit

![](https://i.imgur.com/kBWf1Go.gif)

In the center, you will notice a `WIP` section, which means you have code that is not saved.

By moving files from the `Unstaged Files` section on the right-hand side to the `Staged Files`, you are marking the files to include in the commit (save).

After typing in a message, you can then commit and save your code.  Once you do more work, you will notice more `WIP` code that you can then make another save with another commit later on.

### Upload
First, you will want to log into Github within GitKraken's preferences.

After logging in, you can initialize and upload to Github within the GUI itself.

![](https://i.imgur.com/ugDzbyo.gif)

Your code is now on Github!  Synthesis will automatically pick it up, and show it within the Patcher Browser.

## Versioning
An important part of exposing your patcher to the world is properly versioning.  This helps users control and decide what version of code they want to use.

### Versioned Tags to mark releases
You can stamp specific commits with a tag to mark it as a version users can choose from.  

User's perspective:

![](https://i.imgur.com/i5JWbGB.png)

To create a tag, simply right click the commit you want to mark

![](https://i.imgur.com/20dYGBj.gif)

You can type anything as the tag name, but it is recommended to follow [semantic versioning](https://semver.org/).

### Branches
Branches help to separate stable code from experimental code.  By default, `master`/`main` branch is the published stable code.  One pattern you can choose is to keep the `main` branch as your stable code, while pushing new work to a side `dev` branch until it is deemed stable.

Additionally, extremely experimental code can be put on different named branches.  When working with users on fixing/trying new stuff, you can tell them to use the code from a specific side branch.  If the experiment works out, you can merge the code into `main`, or delete the branch entirely.

User's Perspective:

![](https://i.imgur.com/GzAeLBC.png)

# Build Executable
You can also build an executable, and distribute the `exe` directly for users.  They would then add it as an [External Program Patcher](https://github.com/Mutagen-Modding/Synthesis/wiki/External-Program)