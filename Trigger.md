![Buttons](https://github.com/Juice805/StardewConfigFramework/blob/master/docs/buttons.png)

## Overview
Adding a `ModOptionTrigger` object to your menu displays a Button which can be used to trigger actions in your mod.

## Usage
### Initializing

```c#
ModOptionTrigger myButton = new ModOptionTrigger("mySetting", "Option Label", OptionActionType.GIFT);
```

`ModOptionTrigger` initialization requires an `identifier`, `label`, and `type` but can be initialized with the standard `enabled`. You can then [add it to `ModOptions`](./modoptions#usage).

The `type` argument decides which icon to display and requires a `OptionActionType` enum value which currently includes:

```c#
public enum OptionActionType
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

The event `ActionTriggered ` is triggered every time the button is pressed.

The mod can manually trigger the event with the `Trigger()` method.

## Properties and Methods

### Initializers

```c#
public ModOptionTrigger(string identifier, string labelText, OptionActionType type, bool enabled = true)
```

### Methods

```c#
public void Trigger()
```

### Properties

```c#
public OptionActionType type { get; set; }
```

### Events

```c#
public delegate void ModOptionTriggerHandler(string identifier)
public event ModOptionTriggerHandler ActionTriggered
```