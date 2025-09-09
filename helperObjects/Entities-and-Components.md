As a part of Bosses Helper, I've created various entities, triggers, and components to help streamline certain aspects of the development process required to make a boss.  

These can be separated into two main categories:

- [Loenn Placements](#loenn-placements)
- [Lua Accessible](#lua-accessible)

All entities can be separated into three subcategories as well, depending on what aspect of the Helper they connect to, handling creation and management, including appearance and behavior.

- **Bosses**: Boss entities, attacks, and patterns.
- **Health System**: Player health, which allows the player to "die" multiple times before respawning.
- **Save Point System**: System that forces the Player to respawn at a specified point in a map.

## Loenn Placements

These are entities and triggers that are accessible through the Lönn mapping tool and is the first main way most people will interact with the helper for development. All of these entities and triggers have placement specifications and documentation in this Wiki.

### <a name="loenn-entities"></a>Entities

- Entities

  - Bosses

    - Boss Controller
    - Boss Health Bar

  - Health System

    - Health System Manager
    - Update Safe Blocker
    - Update Safe Unblocker

  - Save Point System

    - Player Save Point
    - Auto Save Point Set

- Triggers

  - Bosses

    - Boss Health Bar Visible

  - Health System

    - Add Health System
    - Enable Health
    - Health System Enabled-Zone
    - Player Health Bar Visible
    - Recover Health

  - Save Point System

    - Save Point Set

## Lua Accessible

These are entities and components that are accessible through Lua scripts and is the second main way most people will interact with the helper for development. Each one also has helper functions to create new ones to use in a Lua script.

All components created with the Lua helper functions must be added manually to the Entity that they will execute on. Likewise, all entities created must also be added manually to the scene through other helper functions.

So far, all entities and Components provided to Lua are related to Bosses, so a distinction between the subcategories won't be listed explicitly.

- Lua Entities

  - Attack Entity
  - Attack Actor

- Components

  - Entity Chain
  - Entity Flagger
  - Entity Timer
  - Entity Checker
