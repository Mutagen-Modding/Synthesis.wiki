This clip is a good visual example of typical usage, but this page will be going over it in more detail.

![Typical Usage](https://i.imgur.com/Wj2fGaF.gif)

# Adding Patchers
## Select a Patcher Type
There are a few alternatives, but the one recommended for new users is the Git Repository patcher.

![Git Repository Patcher](https://i.imgur.com/LP2Q9jy.png)

You can read about the other types of patchers [here](https://github.com/Mutagen-Modding/Synthesis/wiki/Patcher-Types).

## Locate a Patcher
You can either look around in the wild yourself, or you can make use of the built in list of existing patchers.  Within a `Git Repository` patcher, there is a `Browse` section with an automatically populated list:

![Patcher Browser](https://i.imgur.com/63IgcRf.png)

# Customizing Patcher Input
Some patchers either require extra input, or offer customization options via extra settings file.  In the future, this may be added to the GUI, but for now the settings files are located in a folder next to the exe.

The settings files for any give patcher can be found:

**[Path To The Synthesis Exe]/Data/[Patcher Name]/**

Each patcher will expose their settings files in different ways, so refer to the specific patcher for documentation.   Note that not all patchers have extra settings.

# Running the Patcher Pipeline
Once you have a list of patchers, you can run them to create a single `Synthesis.esp` patch file which will contain all the changes from the patchers.  

![Running the Pipeline](https://i.imgur.com/EiKcWex.gif)

You can click on any specific patcher to see specifics about it, or any errors it may have printed. 

# Enable in your Load Order
Once a patch is created, you'll want to use your favorite tool and make sure the results look good and then add the patch to your load order!