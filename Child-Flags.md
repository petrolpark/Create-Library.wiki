[Contaminants](https://github.com/petrolpark/Create-Library/wiki/Contamination) can define "children". These are Contaminants which any contaminable object has by virtue of having the parent Contaminant. For example, the Contaminant `examplemod:non_vegetarian` would be a good candidate for the child of the Contaminant `examplemod:non_vegan` if anything Contaminated as non-vegetarian should also be considered non-vegan.

Contaminants can have any number of children and any number of parents. Note that parents of a parent (etc) are still considered direct parents and are treated the exact same way. Same for children of children (etc). 

Notes on use of Contaminants with children:

- If a Contaminant is added to a Contamination with `IContamination.contaminate(Contaminant)` all of its children will also be added.
- Contaminants cannot be removed from a Contamination with `IContamination.decontaminate(Contaminant)` or `decontaminateOnly(Contaminant)` if they have any parent remaining in the Contamination.
- Removing a Contaminant with `IContamination.decontaminate(Contaminant)` will also remove all of its children that do not have another parent remaining in the Contamination.
- Removing a Contaminant with `IContamination.decontaminateOnly(Contaminant)` will remove that Contaminant, but not any of its children.