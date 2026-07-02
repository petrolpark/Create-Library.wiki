Teams are convenient ways to refer to collections of players. They are separate from, but interact with, vanilla's [scoreboard teams](https://minecraft.wiki/w/Commands/team): the Library does not provide a way to create, add players to or remove players from Teams (this also distinguishes them from FTB Teams, for example). Unlike scoreboard teams and FTB teams, Players can belong to multiple Petrolpark Teams. Information (specifically [data components](https://minecraft.wiki/w/Data_component_format)) can be stored per Team.

The motivation for this system is to allow players to share progress through some upcoming Petrolpark mods.

# Accessing Teams

References to Teams are stored as `ITeam.Provider` objects (non-unique, many instances may exist for the same Team). These provide a `Team` object (unique, one instance per Team) when passed a `Level`. Unlike `ITeams`, `ITeam.Provider`s can be serialized, for example as the `petrolpark:team` data component.

All the Teams of which a player is a member can be accessed with the static method `ITeam.streamAll(Player)`.

The Library provides interfaces allowing players to choose a Team of which they are a member and bind it to an `ItemStack` (whose item implements `ITeamBoundItem`) or block entity (implementing `ITeamBoundBlockEntity`). Clicking with the item (or calling an equivalent method on the block entity) brings up a menu that allows them to select a Team, a reference to which is then stored as a `ITeam.Provider`. This Team (and its components) can then be conveniently accessed through the Item (or Block Entity), by any Players which are a member of the selected Team.

# Built-in Implementations

### Single-Player Teams

All Players, by default, belong to a Team that contains only themselves. 

### Scoreboard Teams

Vanilla Scoreboard Teams count as (Petrolpark) Teams. Like for all (Petrolpark) Teams, data components can be stored per scoreboard teams.

# Custom Implementations

You must extend [`ITeam`](../blob/1.21.1/src/main/java/petrolpark/mc/library/core/world/entity/player/team/ITeam.java) and [`ITeam.Provider`](../blob/1.21.1/src/main/java/petrolpark/mc/library/core/world/entity/player/team/ITeam.java), the latter of which has a `ITeam.ProviderType` "serializer type" object (like used for [[number providers]], loot table entries etc.) that must be registered to the `petrolpark:team_provider_types` registry. `ITeam.Provider` must contain enough information to uniquely identify the Team.

You must also manually store Teams' Data Components. Obviously the built-in implementations are a good indication of how this should be done.

To let the game know if a player is a member of your custom Team implementation, subscribe to [`GatherTeamProvidersEvent`](../blob/1.21.1/src/main/java/petrolpark/mc/library/core/world/entity/player/team/GatherTeamProvidersEvent.java) and add *all* `ITeam.Provider`s of your custom implementation that refer to Teams of which the player is a member.

# Teams in Data Contexts

Teams can be accessed in "data" contexts (e.g. advancements, loot tables, [[Restaurants]]). The Library adds a `LootContextParam`, `petrolpark:team`, which is an `ITeam` object, which is available in certain data contexts (mainly [[Restaurants]]). Information about Teams can be accessed with [Team number providers](Number-Providers#team-number-providers).