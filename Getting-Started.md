## Contents
 - [Requirements](#requirements)
 - [Project Setup](#project-setup)
   - [Add Project Reference](#add-project-reference)
   - [Add Dependency to Manifest](#add-dependency-to-manifest)
   - [Initialize Options Package](#initialize-options-package)

## Requirements
 - [An SMAPI Mod](http://stardewvalleywiki.com/Modding:Creating_a_SMAPI_mod)
 - [NuGet Package](https://www.nuget.org/packages/Juice805.StardewConfigFramework/) or [StardewConfigFramework.dll](https://github.com/StardewConfigMenu/StardewConfigFramework/releases)
 - [Visual Studio](https://www.visualstudio.com)

## Project Setup
After [setting up an SMAPI mod](http://stardewvalleywiki.com/Modding:Creating_a_SMAPI_mod#Create_a_mod) there are a few quick steps to adding your mod to the Mod Config tab.

### Add Framework Reference
First, we need to allow your project to reference the Framework. There are 2 methods:

__NOTE:__ These images are of the Mac client, although Windows has a similar process.

#### NuGet Package (RECOMMENDED)

The [NuGet package](https://www.nuget.org/packages/Juice805.StardewConfigFramework/) makes it quick and easy to add the framework in Visual Studio.

#### Download the DLL (ALTERNATIVE)

__1.__ Open the project Solution in Visual Studio

__2.__ Right click the `References` option in the Solution Explorer, usually on the left side, and select `Edit References`.

![Edit References](https://github.com/StardewConfigMenu/StardewConfigFramework/blob/master/docs/editReferences.png)

__3.__ Select the `.Net Assembly` tab and browse for the downloaded `StardewConfigFramework.dll`. [Download here](https://www.nexusmods.com/stardewvalley/mods/1312). Ensure the assembly file is selected with a check by the name.

![Add Assembly](https://github.com/StardewConfigMenu/StardewConfigFramework/blob/master/docs/addDLL.png)

__4.__ That's it! Hit OK, and you now have a reference to the Framework.

### Add Dependency to Manifest
For the Framework to be accessed it must be loaded before your mod, to ensure this, we will add StardewConfigFramework as a dependency. Add the following lines to your `manifest.json` file.

```json
"Dependencies": [
    { "UniqueID": "Juice805.StardewConfigMenu" }
]
```

For Example, your manifest may look like this:

```json
{
    "Name": "Framework Example",
    "Authour": "Juice805",
    "Version": "1.0.0",
    "Description": "A short description of your app.",
    "UniqueID": "You.ModID",
    "EntryDll": "Example.dll",
    "Dependencies": [
        { "UniqueID": "Juice805.StardewConfigMenu" }
    ]
}
```

For more update to date Manifest examples and properties [check the wiki](https://www.nexusmods.com/stardewvalley/mods/1312)

### Initialize Options Package
Congratulations! You have setup your project and are ready to do some actual work. To begin we will modify your `ModEntry` class by adding a few lines. Notice in the example we add an event handler to `GameEvents.FirstUpdateTick` where we retrieve the menu reference and add the options; this is required as `Helper.ModRegistry.GetApi` cannot be called until all mods `Entry` methods are called as explained on the [wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Integrations#Using_an_API).

There are multiple methods for packaging up your mod's options at this stage: For a mod with multiple option tabs and max configurability use a `TabbedOptionsPackage`, for simpler mods with a single tab it is recommended to use a `SimpleOptionsPackage` which contains convenience methods for a single tab. For the basic example we will use a `SimpleOptionsPackage`. For more information about the differences between the two packages [check the Options Package page](./options-package).

```c#
using System;
using Microsoft.Xna.Framework;
using StardewModdingAPI;
using StardewModdingAPI.Events;
using StardewValley;
using StardewConfigFramework; // Add the framework

namespace YourMod
{
    public class ModEntry: Mod
    {

        internal SimpleOptionsPackage Package;

        /*********
        ** Public methods
        *********/
        /// <summary>The mod entry point, called after the mod is first loaded.</summary>
        /// <param name="helper">Provides simplified APIs for writing mods.</param>
        public override void Entry(IModHelper helper)
        {
            GameEvents.FirstUpdateTick += AddPackageToMenu;
        }

        void AddPackageToMenu(object sender, System.EventArgs e) {
            Menu = Helper.ModRegistry.GetApi<IConfigMenu>("Juice805.StardewConfigMenu");
            Package = new SimpleOptionsPackage(this);
            Settings.AddOptionsPackage(Package);

            // Add options to your package
        }
    }
}
```

That's it! Your mod has a page in the options menu! Check out other pages on the Wiki for detailed instructions on how to use the `IOptionPackage` objects and each option individually