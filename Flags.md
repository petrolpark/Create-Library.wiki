This Library introduces an API for **Flags**. This allows various objects (most prevalently items, but also fluids, entities and some block entities) to have things called **Flags**. Flaggable objects (like item stacks and fluid stacks) either do or do not possess a given Flag. A key feature of these Flags is that they are preserved when crafting.

### Tags vs Flags

Vanilla Minecraft already has a system called "[tags](http://minecraft.wiki/w/Tag)", which are easily confused but differ in several key ways:

|              | Tags | Flags |
|:------------:|------|-------|
| Origin | Vanilla Minecraft | This Library |
| Scope | Any registered "definition" object, e.g. `Item` and `Fluid` | Some "instance" objects. Built-in implementations are for `ItemStack`, `FluidStack` and certain `BlockEntity`s |
| Modification | Modifiable only by datapacks, requiring a reload to update | Modifiable at runtime (in code, by commands, in loot tables, etc.) |
| Perpetuation | `ItemStack`s of `Item`s (for example) have the same tags, regardless of how they were obtained | While some `Item`s (for example) have [intrinsic](#intrinsic-flags) Flags and so their `ItemStack`s are always flagged, generally Flags propagate through crafting and depend on how the `ItemStack` is obtained |
| Appearance | Generally not shown to the player except in advanced tooltips and recipe viewers. It is possible but not mandatory to define a name (which is separate from the internal ID) | Shown in the tooltips of item stacks and names of fluid stacks. A defined name and color are encouraged |

### Definitions

When these words are capitalized in this wiki and in the javadocs, they refer to these definitions:

- **Flag** - A property a flaggable object can have. These are of the class [`Flag`](../blob/1.21.1/src/main/java/petrolpark/mc/library/core/flags/Flag.java).
- **FlagPole** - The set of all Flags possessed by an Item (or other object). Every Item Stack has a unique FlagPole, but they can share Flags. These implement the interface [`IFlagPole`](../blob/1.21.1/src/main/java/petrolpark/mc/library/core/flags/IFlagPole.java).
- **Flaggable** - The whole class of objects that can have FlagPoles. This library supplies two main Flaggables: Items and Fluids.

## Flagged Items

The primary use of Flags are with item stacks, as these are the things players craft with the most. By default, the only items marked as flaggable are most vanilla non-`BlockItem`s, but the system is abstract and can be applied to any item. Items which can be placed as blocks cannot be flagged (easily) as FlagPoles are stored in item stacks' [Components](https://docs.neoforged.net/docs/items/datacomponents/) and these are not preserved when blocks are placed.

You can make an item flaggable by adding it to the item tag `petrolpark:flaggable`. But if you are applying this to `BlockItem`s, getting them to actually remember their FlagPoles when placed must be done in code, usually by storing the FlagPole in a Block Entity associated with the Block. You can use the class [`GenericFlagPole`](../blob/1.21.1/src/main/java/petrolpark/mc/library/core/flags/GenericFlagPole.java) for this, which has the necessary serialization functions.

If you are making a Create add-on, add a [`FlagPoleBehaviour`](../blob/1.21.1/src/main/java/petrolpark/mc/library/compat/create/core/world/block/entity/behaviour/FlagPoleBehaviour.java) to the block entity behaviours. This is done automatically for any Blocks implementing Create's `KineticBlock` and whose block entity types are in the tag `petrolpark:flaggable_kinetic` (the full path is `.../data/petrolpark/tags/block_entity_type/flaggable_kinetic`).

### Recipes

By default, Flags are propagated according to each Flag's [`preservation_proportion`](#defining-flags) for a variety of vanilla and Create processes like Crafting, Smelting, Brewing, Milling and Mixing (to name a few). These can be configured more or less individually in the Library's per-world configs.

It is strongly recommended that if you are developing a mod with this Library as a strict dependent that you propagate Flags in your mod's Recipes whenever they are crafted. This can be as simple as calling the following:

```java
ItemFlagPole.propagate(streamOfMyInputStacks, outputStack);
```

(There are slightly different versions of this method available in the [IFlagPole](../blob/1.21.1/src/main/java/petrolpark/mc/library/core/flags/IFlagPole.java) class, including for mixtures of items and fluids).

This exact thing is done numerous times in the Library's code. See [`CraftingMenuMixin`](../blob/1.21.1/src/main/java/petrolpark/mc/library/mixin/CraftingMenuMixin.java) and [`AbstractCookingRecipeMixin`](../blob/1.21.1/src/main/java/petrolpark/mc/library/mixin/AbstractCookingRecipeMixin.java) for examples. You should also trigger [[Item Decay]] at these points.

## Using Flags in Code

You can obtain the FlagPole of an object with the static method:

```java
IFlagPole.get(Object);
```

However, there are faster methods which are encouraged if you know the type of the object:

```java
ItemFlagPole.get(ItemStack);

FluidFlagPole.get(FluidStack);
```

Once you have a FlagPole, the methods to add and remove Flags are fairly self-explanatory, but are explained in more detail in the javadocs:

```java
IFlagPole<?, ?> flagPole = ItemFlagPole.get(stack); // Get the FlagPole of some ItemStack

flagPole.flag(myFlag);

flagPole.unflag(myFlag);

```

## Using Flags in Datapacks

FlagPoles can also be accessed in data-driven resources like loot tables, advancements and recipes:

Checking Flags:

- Ingredient TODO
- ItemPredicate TODO

Modifying Flags:

- LootItemFunction TODO
- GlobalLootModifier TODO
- The `/petrolpark flag <entities> <flag>` command adds the Flag to the item held in the main hand of targeted entities, similarly to the [`/enchant` command](https://minecraft.wiki/w/Commands/enchant)

## Defining Flags

Flags (as defined above) are data-driven objects, meaning they can be added by datapacks (and any datapack-modifying programs like KubeJS). Flaggables are not. Flags belong to the `petrolpark:flag` data [registry](https://docs.neoforged.net/docs/concepts/registries/) and can be registered in the usual way by adding a file `data/examplemod/petrolpark/flag/my_flag.json` with the following structure:

```json
{
 "preservation_proportion": 0.5,
 "color": 5635925,
 "absent_color": 16733525,
 "children": [
  "examplemod:my_other_flag"
 ]
}
```

- `preservation_proportion` is the required proportion of total input Items (or total millibuckets of input Fluid etc.) which must have this Flag in order for the result to also be given the Flag. It must be a number between `0.0` and `1.0` inclusive.

  For example, if the preservation proportion is `0.5`, then crafting an iron ingot out of 4 flagged and 5 unflagged iron nuggets will produce an unflagged ingot, but 5 flagged nuggets (or more) will produce a flagged ingot. This count only includes flaggable items (e.g. not `BlockItem`s), and does not care about the individual input items, only the *total number*. For example, a pickaxe made from two flagged sticks, one flagged ingot and two unflagged ingots will still produce a flagged product, even though if you consider the ingots alone then under `0.5` of them are flagged. More than `0.5` of *all* the flaggable ingredients are flagged, so the product is too.

  `"preservation_proportion": 0.0` will mean that any flagged inputs at all will produce a flagged output. There still has to be at least one; it won't just apply to every item crafted.

- `color` is the color of the tooltip that renders when an Item Stack has the Flag. This can either be as an (A)RGB color code converted to denary (as above), or an object specifying the fields individually. These are equivalent:

  ```json
  "color": 5635925,
  "color": {
   "r": 85,
   "g": 255,
   "b": 85
  }
  ```
  
  `r`, `g` and `b` can be integers from `0` to `255` inclusive or decimals from `0.0` to `1.0` inclusive, but they must all use the same format.

- `absent_color` is the color of the tooltip that renders when an item stack does not have a Flag, specified in the same format as `color`. Note you will only see this tooltip if the item includes the Flag in the item data map `petrolpark:shown_if_absent_flags`.

- `children` is a list of [[child Flags]] IDs. It can be empty, or just not supplied at all in which case it will default to empty.

You must also add the following entries to your language files (unless your Flag is tagged`petrolpark:hidden`), where `examplemod` and `my_flag` of course match the namespace and file location of your Flag:

```json
 "flag.examplemod.my_flag": "Has my Flag",
 "flag.examplemod.my_flag.absent": "Doesn't have my Flag"
```

### Intrinsic Flags

It may be your wish that all stacks of a particular item (or all fluid stacks of a particular fluid, etc.) have a certain Flag. This is only useful in crafting items that do not intrinsically have that Flag; otherwise you should use a [tag](http://minecraft.wiki/w/Tag) instead of a Flag. You can define intrinsic Flags for items and fluids in the corresponding [data maps](https://docs.neoforged.net/docs/resources/server/datamaps/), both with ID `petrolpark:intrinsic_flags`. These data map files have the following structure:

```json
{
 "values": {
  "#examplemod:always_has_my_flag_1": [
    "examplemod:my_flag_1"
  ],
  "#examplemod:always_has_my_flag_2": [
    "examplemod:my_flag_2"
  ],
 }
}
```

The usual data map features of removal and replacement apply. See the [NeoForge documentation](https://docs.neoforged.net/docs/resources/server/datamaps/) for more information.

## Datapack Structure

If you touch on all of the datapack objects referenced in this article, then the datapack might contain a structure like this:

```
data
├── examplemod
|   ├── petrolpark
|   |   └── flag
|   |       ├── my_flag_1.json
|   |       └── my_flag_2.json
|   └── tags
|       ├── fluid
|       |   ├── always_has_my_flag_1.json
|       |   └── always_has_my_flag_2.json
|       └── item
|           ├── always_has_my_flag_1.json
|           └── always_has_my_flag_2.json
└── petrolpark
    ├── data_maps
    |   ├── fluid
    |   |   ├── intrinsic_flags.json
    |   |   └── shown_if_absent_flags.json
    |   └── item
    |       ├── intrinsic_flags.json
    |       └── shown_if_absent_flags.json
    └── tags
        ├── block_entity_type
        |   └── flaggable_kinetic.json
        ├── fluid
        |   └── flaggable.json
        ├── item
        |   └── flaggable.json
        └── petrolpark
            └── flag
                └── hidden.json
```

While the actual values of `examplemod` and `my_flag_X` will obviously depend on your mod, references to the `petrolpark` namespace in this structure cannot be changed.
