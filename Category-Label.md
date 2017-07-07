![Category Label](https://github.com/Juice805/StardewConfigFramework/blob/master/docs/categoryLabel.png)

## Overview
Adding a `ModOptionCategoryLabel ` object to your menu displays a large Label which takes up an option slot on the page. It cannot be disabled, regardless of the value of `enabled`.

## Usage
### Initializing

```c#
ModOptionCategoryLabel myLabel = new ModOptionCategoryLabel("labelIdentifier", "Category Label");
```

`ModOptionCategoryLabel` initialization requires only an `identifier` and `label`. You can then [add it to `ModOptions`](./modoptions#usage).

## Properties and Methods

### Initializers

```c#
public ModOptionCategoryLabel(string identifier, string label)
```