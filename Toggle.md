![Checkbox](https://github.com/Juice805/StardewConfigFramework/blob/master/docs/checkbox.png)

## Overview
Adding a `ModOptionToggle` object to your menu displays a Checkbox which can be toggled on or off.

## Usage
### Initializing

```c#
ModOptionToggle myCheckbox = new ModOptionToggle("mySetting", "Option Label");
```

`ModOptionToggle` initialization requires only an `identifier` and `label`, but can be initialized with additional arguments `isOn` and the standard `enabled`. You can then [add it to `ModOptions`](./modoptions#usage).

### Reading/Modifying Values

To read the checkbox value check the boolean `IsOn` property. If the checkbox is checked the value is `true`, unchecked is `false`. The event `ValueChanged` is triggered every time the `IsOn` property is _changed_, except on initialization.

The mod can manually change the state of the checkbox by writing to the `IsOn` property or using the `Toggle()` method.

## Properties and Methods

### Initializers

```c#
public ModOptionToggle(string identifier, string labelText, bool isOn = true, bool enabled = true)
```

### Methods

```c#
public void Toggle()
```

### Properties

```c#
public bool IsOn { get; set; }
```

### Events

```c#
public delegate void ModOptionToggleHandler(string identifier, bool isOn)
public event ModOptionToggleHandler ValueChanged
```