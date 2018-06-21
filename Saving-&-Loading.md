StardewConfigFramework has deprecated previous saving and loading methods in 1.1.0 in favor of using default SMAPI configs. Below will be examples how to accomplish saving & loading using SMAPI. Their documentation is [here](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Config). 

## Saving
Saving with your mod's configuration can be done through SMAPI config files.

### Example
In this example, we will create a ModConfig class with simple properties which correspond to our settings. We assign default values for fresh configurations.
```c#
public class ModConfig {
    public bool example = true;
}
```
In ModEntry:
```c#
Settings = IModSettingsFramework.Instance;
var myOptions = new ModOptions(this);
var myConfig = new ModConfig();
Settings.AddModOptions(options);

var checkbox = new ModOptionToggle("example", "Click Me!");
myOptions.AddModOption(checkbox);
```
Next, when we want to save our options we simply extract from our menu components and assign them to the corresponding config property.
```c#
var myToggle = myOptions.GetOptionWithIdentifier<ModOptionToggle>("example")
myConfig.example = myToggle.IsOn;

// Helper is passed from SMAPI on mod load 
Helper.WriteConfig<ModConfig>(myConfig);
```
The config file has now been created! 

## Loading
Loading from the config files is very simple. The following method uses the included SMAPI `Helper` method `ReadConfig` to load from the config JSON file, then use its properties an intial value for the option components. This example uses the `ModConfig` class from the [Saving](#saving) section

In ModEntry:

```c#
Settings = IModSettingsFramework.Instance;
var myOptions = new ModOptions(this);
var config = this.Helper.ReadConfig<ModConfig>();
Settings.AddModOptions(options);

var checkbox = new ModOptionToggle("example", "Click Me!", config.example);
myOptions.AddModOption(checkbox);
```