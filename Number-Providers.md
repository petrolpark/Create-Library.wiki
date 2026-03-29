Vanilla Minecraft has an API that provides [Number Providers](https://minecraft.wiki/w/Loot_table#Number_provider), which are used in Loot Tables, Advancements and other data-driven systems to get numbers. This library provides a few new Number Providers, as well as expanding the system with [Item Stack Number Providers](#item-stack-number-providers), [Entity Number Providers](#entity-number-providers) and [Team Number Providers](#team-number-providers), which are Number Providers parameterized with an Item Stack or Entity respectively. They are a numerical equivalent of [Predicates](https://minecraft.wiki/w/Predicate) (also called Loot Conditions).

This is a list of Number Providers (including Item Stack, Entity and Team Number Providers) added by the library. More comprehensive documentation of each can be found in the JavaDocs.

***

### Conditional

Example:

```json
{
    "type": "petrolpark:conditional",
    "condition": {
        "type": "minecraft:match_tool",
        "predicate": {
            "items": [
                "minecraft:diamond_sword"
            ]
        }
    },
    "pass": {
        "type": "minecraft:constant",
        "value": 0
    },
    "fail": 2,
}
```

Evaluates `condition`, which is a [Loot Item Condition](https://minecraft.wiki/w/Predicate), and returns `pass` or `fail` accordingly, where `pass` and `fail` are both other Number Providers.

### Context Entity Property

Example:

```json
{
    "type": "petrolpark:context_entity_property",
    "target": "this",
    "value": {
        "type": "petrolpark:experience_level"
    }
}
```

Targets an entity available in the Loot Context and returns some value from them. `target` can take these values:
- `this` - Loot Context Param: `minecraft:this_entity`. The entity which died (if this is a mob loot table), or the player in most loot tables.
- `killer` - Loot Context Param: `minecraft:killer_entity`. The entity which killed the entity that died (if this is a mob loot table)
- `direct_killer` - Loot Context Param: `minecraft:direct_killer_entity`. The direct entity that killed this entity (for example, `direct_killer` might be an Arrow Entity where `killer` was the Player that shot it)
- `killer_player` - Loot Context Param: `minecraft:last_damage_player`. The last player to do damage to this entity.
- A *namespaced* ID of a `LootContextParam<Entity>`, including any of those listed above (such as `petrolpark:customer_entity`).

Make sure you consult the Minecraft code to know which Loot Parameter corresponds to which entity in each circumstance.

 `value` must be an [Entity Number Provider](#entity-number-providers).

### Tool Property

Example:

```json
{
    "type": "petrolpark:tool_property",
    "value": {
        "type": "petrolpark:count"
    }
}
```

Gets the tool Item Stack available in the Loot Context and returns some value from them. `value` must be an [Item Stack Number Provider](#item-stack-number-providers). Note that the `minecraft:tool` Loot Context Param is not available in some Loot Contexts (such as when an entity is killed, for which you might want to use a [Context Entity Property](#context-entity-property) Provider with an [Equipment Property](#equipment-property) Provider to get the mainhand weapon).

### Polynomial

Example:

```json
{
    "type": "polynomial",
    "value": {
        "type": "minecraft:constant",
        "value": 2.7
    }
    "coefficients": [
        0.0,
        1.0,
        {
           "type": "minecraft:uniform",
           "min": 0.2
           "max": 0.7
        }
    ]
}
```

Returns the evaluation of a polynomial where `value`, a Number Provider, is the "x" and the entries of `coefficients`, a list of Number Providers, are the ordered coefficients including the constant.

### Sigmoid

Example:

```json
{
    "type": "petrolpark:sigmoid",
    "shallowness": 0.1,
    "midpoint": 0,
    "value": {
       "minecraft:uniform",
       "min": 0.0,
       "max": 8.0
    }
}
```

Returns `1 / (1 + exp((midpoint - value) / shallowness))`, where all three fields are Number Providers. In this example the first two are using inline definitions.

***

## Group Function Number Providers

This subset of Number Providers perform operations on lists of other Number Providers. They all have a field `values` which expects an array of other Number Providers (inline constant Number Providers are acceptable, such as in all the examples given here). Negative numbers work as expected.

### Sum

Example:

```json
{
    "type": "petrolpark:sum",
    "values": [
        1.0,
        2.0
    ]
}
```

Returns the sum of the return result of all Number Providers in the list (this example: `3.0`).

### Product

Example:

```json
{
    "type": "petrolpark:product",
    "values": [
        1.0,
        2.0
    ]
}
```

Returns the product of the return result of all Number Providers in the list (this example: `2.0`).

### Mean

Example:

```json
{
    "type": "petrolpark:mean",
    "values": [
        1.0,
        2.0
    ]
}
```

Returns the arithmetic mean of the return result of all Number Providers in the list (this example: `1.5`).

### Max/Min

Example:

```json
{
    "type": "petrolpark:max",
    "values": [
        1.0,
        2.0
    ]
}
```

Returns the maximum (or minimum, with `"type": "petrolpark:min"`) of the return result of all Number Providers in the list (this example: `2.0`).

# Item Stack Number Providers

Item Stack Number Providers generate numbers based on properties of the Item Stack. Whenever they are used, a valid Item Stack will be available in context, but be aware that this may be empty.

### Flat

Example:

```json
{
    "type": "petrolpark:flat",
    "value": {
        "type": "minecraft:constant",
        "value": 5.0
    }
}
```

Returns the value of the given [Number Provider](https://minecraft.wiki/w/Loot_table#Number_provider), ignoring the Item Stack entirely.

### Count

Example:

```json
{
    "type": "petrolpark:count"
}
```

No fields. Returns the count of the Item Stack.

### Enchantment

Example:

```json
{
    "type": "petrolpark:enchantment_level",
    "enchantment": "minecraft:sharpness"
}
```

Returns the level of the given Enchantment on the Item Stack. If the Item Stack does not have that Enchantment it will give `0`. The field `enchantment` must be the valid ID of an Enchantment.

***

# Entity Number Providers

Entity Number Providers generate numbers based off of properties of an Entity. Whenever they are used, a valid Entity will be available.

### Flat

Example:

```json
{
    "type": "petrolpark:flat",
    "value": {
        "type": "minecraft:constant",
        "value": 5.0
    }
}
```

Returns the value of the given [Number Provider](https://minecraft.wiki/w/Loot_table#Number_provider), ignoring the Entity entirely.

### Attribute

Example:

```json
{
    "type": "petrolpark:attribute",
    "attribute": "minecraft:movement_speed"
}
```

Returns the Entity's value of the given [Attribute](https://minecraft.wiki/w/Attribute), or `0` if the Entity does not have that Attribute.

### Experience Level

Example:

```json
{
    "type": "petrolpark:experience_level"
}
```

No fields. Returns the Experience Level of the Entity if they are a Player, or `0` otherwise.

### Equipment Property

Example:

```json
{
    "type": "petrolpark:equipment_property",
    "slot": "mainhand",
    "value": {
        "type": "petrolpark:count"
    }
}
```

Gets the Item in a slot of an Entity (if they have one) and gets some value from it. `slot` can be any of `mainhand`, `offhand`, `feet`, `legs`, `chest` or `head`. `value` must be an [Item Stack Number Provider](#item-stack-number-providers).

***

# Team Number Providers

Team Number Providers generate numbers based on properties of a [Team](Teams). Whenever they are used, a valid Team will be available in context.

### Flat

Example:

```json
{
    "type": "petrolpark:flat",
    "value": {
        "type": "minecraft:constant",
        "value": 5.0
    }
}
```

Returns the value of the given [Number Provider](https://minecraft.wiki/w/Loot_table#Number_provider), ignoring the Team entirely.

### Member Count

Example:

```json
{
    "type": "petrolpark:member_count"
}
```

No fields. Returns the number of members in the Team.

### Member Reduction

Example:

```json
{
    "type": "petrolpark:member_reduction",
    "value": {
        "type": "petrolpark:experience_level"
    },
    "function": "petrolpark:mean"
}
```

Applies an [Entity Number Provider](#entity-number-providers) to all members of the team, then reduces them to a single value. `value` is the Entity Number Provider and `function` is the ID of a [Group Function Number Provider](#group-function-number-providers) to be applied to the values.
