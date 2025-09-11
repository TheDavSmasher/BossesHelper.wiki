As a part of Bosses Helper, I've created various entities, triggers, and components to help streamline certain aspects of the development process required to make a boss.  

These can be separated into two main categories:

- [Loenn Placements](#loenn-placements)
- [Lua Accessible](#lua-accessible)

All entities can be separated into three subcategories as well, depending on what aspect of the Helper they connect to, handling creation and management, including appearance and behavior.

- **Bosses**: Boss entities, attacks, and patterns.
- **Health System**: Player health, which allows the player to "die" multiple times before respawning.
- **Save Point System**: System that forces the Player to respawn at a specified point in a map.

# Loenn Placements

These are entities and triggers that are accessible through the Lönn mapping tool and is the first main way most people will interact with the helper for development. All of these entities and triggers have placement specifications and documentation in this Wiki.

## Entities

<a name='loenn-entity-bosses'></a>All entities under the **Bosses** subcategory.

- [Boss Controller](Boss-Controller)
- [Boss Health Bar](Boss-Health-Bar)

---

<a name='loenn-entity-health-system'></a>All entities under the **Health System** subcategory.

- [Health System Manager](Player-Health-System)
- [Update Safe Blocker](Player-Health-System#update-safe-blocker)
- [Update Safe Unblocker](Player-Health-System#update-safe-unblocker)

---

<a name='loenn-entity-save-point-system'></a>All entities under the **Save Point System** subcategory.

- [Player Save Point](Global-Save-Point)
- [Auto Save Point Set](Global-Save-Point#auto-save-point-set)

## Triggers

<a name='loenn-trigger-bosses'></a>All triggers under the **Bosses** subcategory.

- [Boss Health Bar Visible](Boss-Health-Bar#visibility-trigger)

---

<a name='loenn-trigger-health-system'></a>All triggers under the **Health System** subcategory.

- [Add Health System](Player-Health-System#add-health-system-trigger)
- [Enable Health](Player-Health-System#enable-health-trigger)
- [Health System Enabled-Zone](Player-Health-System#health-system-enabled-zone-trigger)
- [Recover Health](Player-Health-System#recover-health-trigger)
- [Player Health Bar Visible](Player-Health-System#visibility-trigger)

---

<a name='loenn-trigger-save-point-system'></a>All triggers under the **Save Point System** subcategory.

- [Save Point Set](Global-Save-Point#save-point-set-trigger)

# Lua Accessible

These are entities and components that are accessible through Lua scripts and is the second main way most people will interact with the helper for development. Each one also has helper functions to create new ones to use in a Lua script.

All components created with the Lua helper functions must be added manually to the Entity that they will execute on. Likewise, all entities created must also be added manually to the scene through other helper functions.

So far, all entities and Components provided to Lua are related to Bosses, so a distinction between the subcategories won't be listed explicitly.

## Entities

- [Attack Entity](Attack-Entity-and-Actor#attack-entity)
- [Attack Actor](Attack-Entity-and-Actor#attack-actor)

## Components

- [Entity Chain](Entity-and-State-Components#entity-chain)
- [Entity Flagger](Entity-and-State-Components#entity-flagger)
- [Entity Timer](Entity-and-State-Components#entity-timer)
- [Entity Checker](Entity-and-State-Components#entity-checker)
