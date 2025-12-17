This Library introduces an API for **Contamination**. This allows various objects (most prevalently Items, but also Fluids, Entities and some Block Entities) to have things called **Contaminants**. These are simple flags that these contaminable things either do or do not possess. A key feature of these Contaminants is that they are preserved when crafting with Items.

### Definitions as used in the API

- **Contaminant** - A property a contaminable object can have. These are of the class `Contaminant`.
- **Contamination** - The set of all Contaminants possessed by an Item (or other object). Every Item Stack has a unique Contamination, but they can share Contaminants. These implement the interface `IContamination`.
- **Contaminable** - The whole class of objects that can have Contaminations. This library supplies two main Contaminables: Items and Fluids.

## Using Contamination in Game

You can obtain the Contamination of an object with the static method:

```java
IContamination.get(Object)
```

However, there are faster methods for if you know the type of the object:

```java
ItemContamination.get(ItemStack)

FluidContamination.get(FluidStack)
```

Once you have a Contamination, the methods to add and remove Contaminants are fairly obvious:

```java
IContamination<?, ?> contamination = ItemContamination.get(stack); // Get the Contamination of some ItemStack

contamination.contaminate(myContaminant)

contamination.decontaminate(myContaminant)

```

## Defining Contaminants

Contaminants (as defined above) are data-driven objects, meaning they can be added by datapacks (and any datapack-modifying programs like KubeJS). Contaminables are not.

Contaminants belong to the `petrolpark:contaminant` [Registry](https://docs.neoforged.net/docs/concepts/registries/) and can be registered in the usual way by adding a file `data/yourmodid/petrolpark/contaminant/your_contaminant` with the following contents:

```json
{
 "preservationProportion": 0.5,
 "color": 5635925,
 "absentColor": 16733525,
 "children": [
  "yourmodid:other_contaminant
 ]
}
```

