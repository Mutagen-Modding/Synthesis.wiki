# User Data Folder
Synthesis looks in a specific folder for user input:
`[Exe Path]/Data/[Name of Patcher]/`

This path is provided to the patcher via the `state.ExtraSettingsDataPath` variable.

```csharp
string settingsPath = Path.Combine(state.ExtraSettingsDataPath, "settings.json");
if (!File.Exists(settingsPath)) throw new ArgumentException($"Required settings missing! {settingsPath}");
```

The above is an example of looking for a `settings.json`'s existence.  The content you require to be present in your patcher's Data folder is up to you, as well as the responsibility for parsing/reading that data.

# Default Settings
If you want to provide your users with some default settings, you can place files within a `Data` subfolder next to your `.csproj` file.  Synthesis will look for files in this location, and copy them to the User Data Folder so that they have a baseline to work with.

`[Path To Solution Folder]/[Path To Project Folder]/Data/[... Any default files ...]`

The default files you define within your project will only be copied over to the User Data Folder if it is empty for your patcher.  For example, if content already exists within `[Exe Path]/Data/[Name of Patcher]/`, then no files will ever be copied into it.  It is assumed the user might have customized the files and would prefer not to lose their changes.  To have settings revert to default, just inform the user to delete the settings folder for your patcher, and it will be replaced with the defaults.

# Future Plans
The above systems are very simplistic.  Future plans include more convenient out-of-the-box GUI controls for patchers, which can offer basic settings without any need to interact with json or raw files directly, for the developer or the user.