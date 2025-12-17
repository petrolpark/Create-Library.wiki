The Recycling system is an attempt at a versatile and balanced "uncrafting" API. If you wish to get the results of recycling an Item, you can do this like so:

```java
RecyclingOutputs outputs = RecyclingManager.getRecyclingOutputs(level, stack);
```

This returns a `RecyclingOutputs` object, which is a list of Item Stacks and the expected counts of each. This can be interpreted as a guaranteed count plus a chance at another, and you can roll these results like so:

``` java
outputs.rollStacks(level.random);
```

It tries to automatically produce sensible recycling outputs for vanilla and modded Items. The Library attempts to do this by:

1. Check if there is a [Direct Recycling Recipe](#direct-recycling-recipes) for the Item Stack, and if so get its outputs directly and go to step 4.
2. Check for any Recipes that produce the Item Stack and implement `IRecyclableRecipe`, and if so try and get its outputs directly and go to step 4.
3. Check for any other Recipes whose Recipe Types are `#petrolpark:recyclable`, and try and find [inverses for every Ingredient](#ingredient-inverses) that Recipe has
4. Apply [Recipe Outputs Modifiers](#recipe-outputs-modifiers)

### Ingredient Inverses



### Register Recipe Types to Generate Recycling Recipes For

Implementing `IRecyclableRecipe` provides the greatest control, but is unnecessary if you will just find the [inverses of each Ingredient](#ingredient-inverses). If your Recipe is simple like this, you can simply tag the `RecipeType` with `petrolpark:recyclable`.

### Direct Recycling Recipes

### 