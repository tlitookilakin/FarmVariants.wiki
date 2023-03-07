## Basic Setup
If you're new to modding or just don't like json, this is a great option for simple variants! However, it still requires you to use a [manifest](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Manifest). The ID for this mod is `tlitookilakin.FarmVariants`, which you will want to register your mod as a content pack for. Like so-
```json
"ContentPackFor" : {
  "UniqueId": "tlitookilakin.FarmVariants"
}
```

## Folder Structure
* Your mod folder should have a subfolder called `Maps` in it; this is where Farm Variants looks for map files. 
* `Maps` should then have folders in it named with the IDs of the farm layouts you want to add variants for. These can be any of the vanilla types (`Standard`, `Riverland`, `Forest`, `Hilltop`, `Wilderness`, `FourCorners`, or `Beach`) or the ID of a [custom farm type](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.5.5#Custom_farm_types).
* In each of these subfolders, you place the maps that you want to register as variants. These should all be `.tmx` files; Farm Variants does not support using `.tbin` files in content packs. If you're not sure what type of file your maps are, try to load the game with your content pack; Farm Variants will warn you about any `.tbin`s it finds.

## Making sure it worked
You can use the console command `farm_variant list` to see a list of available variants. If it's set up right, you should see your variants in the list, prefixed with your mod's ID. If you don't see them, try looking through the game log. Farm Variants & SMAPI will usually tell you if you did something wrong.

You can also use the `farm_variant set` command to manually switch to your variant to make sure everything looks right.

## Hot Reloading
Farm Variants has a limited hot reload feature- you can use the console command `farm_variant reload` while a save is loaded to reload the map of the current variant, so you can make tweaks without relaunching the game.