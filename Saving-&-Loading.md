With StardewConfigFramework not only is the creation of options simple but saving and loading user configuration data is just as easy. This page will walk you through the basics.

## Saving
Saving with StardewConfigFramework is done through SMAPI and is done using the `ModOptions` object.

```c#
ModOptions myOptions = new ModOptions(myMod);
// Add/Change Settings

myOptions.SaveUserSettings();
```

`SaveUserSettings()` or `SaveCharacterSettings(string farmerName)` can be used to load configuration data. `SaveUserSettings` loads from `StardewConfig.json` in your mods folder, while `SaveCharacterSettings` loads from `StardewConfig-CHARACTERNAME.json` for loading individual game save options. Only one of these sets of options can be used at a time.

## Loading
Loading from the config files is very simple. One method of loading save data is as follows

```c#
var myOption = options.GetOptionWithIdentifier<ModOptionToggle>("myOption") ?? new ModOptionToggle("myOption", "My Label");
options.AddModOption(disableDrop);
```

This method will retrieve the setting for the identifier `"myOption"` as a `ModOptionToggle` object or return null if the identifier is not found or is of a different type. If the load returns null a new `ModOptionToggle` will be created with the same identifier. The loaded or new ModOption is then added to the menu.

It should be noted that when adding an item it will remove any other item with the same identifier. 