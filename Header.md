![Category Label](https://github.com/Juice805/StardewConfigFramework/blob/master/docs/categoryLabel.png)

## Overview
Adding a `ConfigHeader` object to your menu displays a large Label which takes up an option slot on the page. It cannot be disabled, regardless of the value of `enabled`.

## Usage

### Initializing

```c#
ConfigHeader myHeader = new ConfigHeader("headerIdentifier", "Category Header");
```

`ConfigHeader` initialization requires only an `identifier` and `label`. You can then add it to an [`OptionsTab`](./options-tab).

### Initializers

```c#
public ConfigHeader(string identifier, string label)
```
