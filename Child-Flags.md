[Flags](https://github.com/petrolpark/Create-Library/wiki/Flags) can define "children". These are Flags which any flaggable object has by virtue of having the parent Flag. For example, the Flag`examplemod:non_vegetarian` would be a good candidate for the child of the Flag `examplemod:non_vegan` if anything Flagged as non-vegetarian should also be considered non-vegan.

Flags can have any number of children and any number of parents. Note that parents of a parent (etc) are still considered direct parents and are treated the exact same way. Same for children of children (etc). 

Notes on use of Flags with children:

- If a Flag is added to a FlagPole with `IFlagPole.flag(Flag)` all of its children will also be added.
- Flags cannot be removed from a Flag with `IFlagPole.unflag(Flag)` or `unflagOnly(Flag)` if they have any parent remaining in the FlagPole.
- Removing a Flag with `IFlagPole.unflag(Flag)` will also remove all of its children that do not have another parent remaining in the FlagPole.
- Removing a Flag with `IFlagPole.unflageOnly(Flag)` will remove that Flag, but not any of its children.