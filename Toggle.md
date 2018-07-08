![Checkbox](https://github.com/Juice805/StardewConfigFramework/blob/master/docs/checkbox.png)

## Overview
Adding a `ConfigToggle` object to your menu displays a Checkbox which can be toggled on or off.

## Usage

### Initializing

```c#
ConfigToggle myCheckbox = new ConfigToggle("mySetting", "Option Label");
```

`ConfigToggle` initialization requires only an `identifier` and `label`, but can be initialized with additional arguments `isOn` and the standard `enabled`. You can then add it to an [ `OptionsTab`](./options-tab#usage).

### Reading/Modifying Values

To read the checkbox value check the boolean `IsOn` property. If the checkbox is checked the value is `true`, unchecked is `false`. The event `StateDidChange` is triggered every time the `IsOn` property is _changed_, except on initialization.

The mod can manually change the state of the checkbox by writing to the `IsOn` property or using the `Toggle()` method.

## Properties and Methods

### Initializers

```c#
ConfigToggle(string identifier, string labelText, bool isOn = true, bool enabled = true)
```

### Properties

```c#
bool IsOn { get; set; }
```

### Methods

```c#
void Toggle();
```

### Events

```c#
event ToggleHandler StateDidChange;
```