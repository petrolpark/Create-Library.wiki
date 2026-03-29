Teams are convenient ways to refer to collections of Players. They are separate from, but interact with, Vanilla's [Scoreboard Teams](https://minecraft.wiki/w/Commands/team): the Library does not provide a way to create, add Players to or remove Players from Teams. Unlike Scoreboard Teams, Players can belong to multiple Teams. Information (specifically [Data Components](https://minecraft.wiki/w/Data_component_format)) can be stored per Team.

The motivation for this system is to allow Players to share progress through some upcoming Petrolpark mods.

# Accessing Teams

References to Teams are stored as `ITeam.Provider` objects (non-unique, many instances may exist for the same Team). These provide a `Team` object (unique, one instance per Team) when passed a `Level`. Unlike `ITeams`, `ITeam.Provider`s can be serialized, for example in the `petrolpark:team` Data Component.

# Built-in Implementations

### Single-Player Teams

All Players, by default, belong to a Team that contains only themselves. 

### Scoreboard Teams

Vanilla Scoreboard Teams count as (Petrolpark) Teams. Like for all (Petrolpark) Teams, Data Components can be stored per Scoreboard Teams.