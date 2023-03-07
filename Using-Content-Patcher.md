This guide assumes that you are already familiar with the general process of creating a content patcher pack. For more information, see the [Content Patcher docs](https://github.com/Pathoschild/StardewMods/blob/stable/ContentPatcher/docs/author-guide.md).

## Tokens
Farm Variants registers one custom token with content patcher: `tlitookilakin.FarmVariants/Variant`, which contains the name of the variant currently in use. This will have no value if a world is not loaded, and will be `Default` if a variant is not in use. This can be used in combination with CP's [`FarmType` token](https://github.com/Pathoschild/StardewMods/blob/stable/ContentPatcher/docs/author-guide/tokens.md#world) to apply edits when a specific farm and variant are loaded.

## Loading the map
First, you need to tell the game where to find the map, which you can do with a simple `Load` patch-
```js
{
  "Action": "Load",
  "Target": "Maps/my_variant_mapname_whatever",
  "FromFile": "assets/mymap.tmx"
}
```
The map can be named anything, but it MUST be located somewhere in `Maps`.

## Registering the variant
Now that the game knows where to find the map, you can tell Farm Variants about it. This requires an `EditData` patch, and should use `Fields` to maximize compatibility.
```js
{
  "Action": "EditData",
  "Target": "Mods/FarmVariants/Data",
  "Fields": {
    "Standard" : {
      "myvariantid" : "my_variant_mapname_whatever"
    }
  }
}
```
This example tells farm variants that there is a variant of the `Standard` farm layout with id `myvariantid`, and that the map can be found in Maps/`my_variant_mapname_whatever`. The farm layout can be any of the vanilla types (`Standard`, `Riverland`, `Forest`, `Hilltop`, `Wilderness`, `FourCorners`, or `Beach`) or the ID of a [custom farm type](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.5.5#Custom_farm_types).

And you're all set! You can check to see if your variant was registered using the `farm_variant list` command.