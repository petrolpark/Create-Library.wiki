**Wooden Items** refers specifically to Blocks and Items that can be crafted out of any wood, vanilla or modded, which this library provides. This information is stored in the `petrolpark:wood` Data Component (for Items).

## Models

To create a model for a Wooden Item, use the `petrolpark:wooden` geometry loader and place the file in the usual place. This has a single parameter, `template`, which should be the model of the item with the **oak** equivalent for all wood textures. For example, the following just copies the model for Logs:

```json
{
 "type": "petrolpark:wooden",
 "base": {
  "parent": "minecraft:block/cube_column",
  "textures": {
    "end": "minecraft:block/oak_log_top",
    "side": "minecraft:block/oak_log"
  }
 }
}
```

The textures which will be replaced are unfortunately hard-coded, and are limited to:

- `minecraft:block/oak_planks`
- `minecraft:block/oak_log`
- `minecraft:block/oak_log_top`
- `minecraft:block/stripped_oak_log`
- `minecraft:block/stripped_oak_log_top`
- `minecraft:block/oak_door_top`
- `minecraft:block/oak_door_bottom`
- `minecraft:block/oak_trapdoor`

For each texture, the library will try to search for the matching texture for the type of wood given in the `petrolpark:wood` Data Component. Each texture will default to oak.

## Crafting Recipes

For your Item to be crafted from arbitrary wood types, you must use a `petrolpark:wooden_crafting_shaped` Recipe. This is formatted like a vanilla [shaped Recipe](https://minecraft.wiki/w/Recipe#crafting_shaped), with the exception that certain symbols are reserved for certain Item tags. These are:




