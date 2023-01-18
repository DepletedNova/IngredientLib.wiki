# IngredientLib Wiki
This is a work-in-progress wiki. Suggestions are welcome in the Issues tab.
***
## How can I use this in my mod?
IngredientLib can be downloaded in two ways: through the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2913877103) and through [GitHub releases](https://github.com/DepletedNova/IngredientLib/releases). The two are functionally the same and the GitHub releases will not work with BepInEx or Melonloader. The GitHub releases variant will function in the PlateUp Mods folder and thus can be referenced through such.\
\
If downloaded solely via the workshop, the mod can be referenced from this folder: `Program Files (x86)\Steam\steamapps\workshop\content\1599600\2913877103`\
\
To use in your mod, you can either reference the IDs of the `GameDataObjects` utilizing the [References](https://github.com/DepletedNova/IngredientLib/blob/master/References.cs) class (see [GameDataObject IDs](https://github.com/DepletedNova/IngredientLib/wiki/GameDataObject-IDs)) or you can use `GDOUtils` from [KitchenLib](https://github.com/KitchenMods/KitchenLib) to acquire the objects from any given class itself.