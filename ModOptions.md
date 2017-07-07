## Overview

The `ModOptions` object is used to contain all of your `ModOption` objects in a single index-able location. It also allows for easy passing of data between your mod and the StardewConfigMenu mod which displays the components.

## Usage

Each mod should create only a single `ModOptions` instance. Good practice would be to create the object during the SMAPI `Entry()` method and assign it to a static property. The constructor must be passed the `Mod` object for logging and manifest information.

```c#
public class ModEntry: Mod
{
    internal static ModOptions MyOptions;

    public override void Entry(IModHelper helper)
    {
        var settingsFramework = IModSettingsFramework.Instance;
        ModEntry.MyOptions = new ModOptions(this);
        settingsFramework.AddModOptions(MyOptions);
    }
}
```

Once you have created the static `ModOptions` object, you can begin adding to it anywhere.

```c#

internal class myClass 
{ 
    internal myMethod() {
        var label = new ModOptionCategoryLabel("catlabel", "Category Label");
        ModEntry.MyOptions.AddModOption(label);
    }
}
```

This will add a category label to the last position of your mods settings page. You will likely want to create references to each `ModOption` before adding them to `ModOptions` to allow for later modifications or reading user inputs. For more information on the individual `ModOption` classes, see their Wiki pages.


## Properties and Methods

### UNDER CONSTRUCTION