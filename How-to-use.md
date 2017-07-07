## Overview
This page gives a broad overview of how to use this framework's objects to insert your mod's options into the StardewConfigMenu.

## IModSettingsFramework.Instance
The first task your mod must do is connect to the StardewConfigMenu mod. This is done by [accessing the static reference](https://github.com/Juice805/StardewConfigMenu/wiki/modoptions#usage) to the running IModSettingsFramework instance. We can guarantee this Instance is running by ensuring StardewConfigMenu is [specified as a dependency for your mod](https://github.com/Juice805/StardewConfigMenu/wiki/getting-started#add-dependency-to-manifest).

## ModOptions
After connecting, your mod must add options. The `ModOptions` object is your mod's container for all its options. It allows for easy transport between the StardewConfigMenu and your mod, as well as providing modders with an easy way to retrieve settings after they've been added. Only one `ModOptions` object should be made per mod, adding any subsequent `ModOptions` objects will replace the original object.

## ModOption
The `ModOption` class is the base class for every type of option i.e. Toggle, Stepper, Dropdown etc. This base class cannot be created. Subclasses of `ModOption` are created such as `ModOptionToggle` and added to your `ModOptions` object. In the following examples myOptions is the mod's `ModOptions` object:

```c#
ModOptionToggle newCheckbox = new ModOptionToggle("someSetting", "Label For Setting");
myOptions.AddModOption(newCheckbox);
```

It is recommended that modders keep the reference (`newCheckbox` in the example) to the `ModOption` for reading values or listening for changes. However, it is not required as they can be retrieved by identifier or index from the `ModOptions` object.

When retrieving options back from a mod's `ModOptions` object they will be returned as a `ModOption` and will need to be cast as the proper subclass, usually, the modder will know what type to cast it as by referencing the `ModOption`'s Identifier property. For Example:

```c#
ModOptionToggle myCheckbox = (ModOptionToggle) myOptions.GetOptionWithIdentifier("someSetting");
```

Now `myCheckbox` can be checked for the specific properties of the `ModOptionToggle` class.

For more information on specific subclasses of `ModOption` check their individual pages.