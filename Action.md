![Buttons](https://github.com/Juice805/StardewConfigFramework/blob/master/docs/buttons.png)

## Overview
Adding a `ConfigAction` object to your menu displays a Button which can be used to trigger actions in your mod.

## Usage

### Initializing

```c#
ConfigAction myButton = new ConfigAction("mySetting", "Option Label", OptionActionType.GIFT);
```

`ConfigAction` initialization requires an `identifier`, `label`, and `type` but can be initialized with the standard `enabled`. You can then add it to an [`OptionsTab`](./options-tab#usage).

The `type` argument decides which icon to display and requires a `ButtonType` enum value which currently includes:

```c#
public enum ButtonType
{
    OK, SET, CLEAR, DONE, GIFT
}
```

The corresponding icons are as follows:

![OK](https://github.com/Juice805/StardewConfigMenu/blob/master/docs/buttonicons/ok.png)
![SET](https://github.com/Juice805/StardewConfigMenu/blob/master/docs/buttonicons/set.png)
![CLEAR](https://github.com/Juice805/StardewConfigMenu/blob/master/docs/buttonicons/clear.png)
![DONE](https://github.com/Juice805/StardewConfigMenu/blob/master/docs/buttonicons/done.png)
![GIFT](https://github.com/Juice805/StardewConfigMenu/blob/master/docs/buttonicons/gift.png)

### Reading/Modifying Values

The event `ActionWasTriggered` is triggered every time the button is pressed.

The mod can manually trigger the event with the `Trigger()` method.

## Properties and Methods

### Initializers

```c#
ConfigAction(string identifier, string labelText, ButtonType type, bool enabled = true);
```

### Methods

```c#
void Trigger();
```

### Properties

```c#
ButtonType type { get; set; }
```

### Events

```c#
event ActionHandler ActionWasTriggered;
```