StardewConfigFramework has deprecated previous saving and loading methods in 2.0 in favor of using default SMAPI configs. Below will be examples how to accomplish saving & loading using SMAPI. Older framework versions can use the deprecated instructions below.



# Deprecated
### Please use SMAPI Methods for saving and loading configs. Use component initializers to load config settings.

With StardewConfigFramework not only is the creation of options simple but saving and loading user configuration data is just as easy. This page will walk you through the basics.

## Saving
Saving with StardewConfigFramework is done through SMAPI using the `ModOptions` object.

```c#
ModOptions myOptions = new ModOptions(myMod);
// Add/Change Settings

myOptions.SaveUserSettings();
```

`SaveUserSettings()` or `SaveCharacterSettings(string farmerName)` can be used to load configuration data. `SaveUserSettings` loads from `StardewConfig.json` in your mods folder, while `SaveCharacterSettings` loads from `StardewConfig-CHARACTERNAME.json` for loading individual game save options. Only one of these sets of options can be used at a time.

## Loading
Loading from the config files is very simple. One method of loading saved data is as follows

In ModEntry:

```c#
Settings = IModSettingsFramework.Instance;
var options = ModOptions.LoadUserSettings(this);
Settings.AddModOptions(options);
```

`ModOptions.LoadUserSettings` will attempt to load from the `StardewConfig.json`, if nothing is found, an empty `ModOptions` object is created. `ModOptions.LoadCharacterSettings` can also be used to load specific character settings. 

After retrieving a `ModOptions` object from the JSON file the version in which it was created can be checked. This allows modders to ensure valid config files between versions. Should the version be too low simply recreate a fresh `ModOptions` or fix the necessary options.

Now that the saved `ModOptions` are loaded we can retrieve an individual `ModOption` with the following:

```c#
var myOption = options.GetOptionWithIdentifier<ModOptionToggle>("myOption") ?? new ModOptionToggle("myOption", "My Label");
options.AddModOption(disableDrop);
```

This method will retrieve the setting for the identifier `"myOption"` as a `ModOptionToggle` object or return null if the identifier is not found or is of a different type. If the load returns null a new `ModOptionToggle` will be created with the same identifier. The loaded or new ModOption is then added to the menu.

It should be noted that when adding an item it will remove any other item with the same identifier. 