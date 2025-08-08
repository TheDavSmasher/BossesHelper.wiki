![Bosses Helper Logo](modLogo.png)

**Current Version**: `1.1.3`

---

This is a helper specifically designed to allow the creation of custom bosses within a Celeste map, fully customizable through input in the map editor or utilizing user-provided .xml and .lua files to execute attacks, cutscenes, and more.

## Layout

- [Boss Setup](Boss-Setup)
  - [Basic Setup Entries](Boss-Setup#basic-setup-entries)
  - [Custom File Entries](Boss-Setup#custom-file-entries)
  - [Other Entries](Boss-Setup#other-entries)
- [Lua Helper Functions](Boss-Lua-Helper-Functions)
- [File Formats](File-Formats)
  - [XML](File-Formats#xml-files)
    - [Hitbox Metadata](File-Formats#hitbox-metadata)
    - [Patterns](File-Formats#patterns)
  - [Lua](File-Formats#lua-files)
    - [Attacks](File-Formats#attacks)
    - [Events](File-Formats#events)
    - [Functions](File-Formats#functions)
- [Helper Objects and Components](Helper-Objects-and-Components)
- [Boss Health Bar](Boss-Health-Bar)
  - [Countdown](Boss-Health-Bar#countdown)
  - [Health Icons](Boss-Health-Bar#health-icons)
  - [Shrinking Bar](Boss-Health-Bar#shrinking-bar)
- [Player Health System](Player-Health-System)
  - [Setup Entries](Player-Health-System#setup-entries)
  - [Health Bar Entries](Player-Health-System#health-bar-entries)
  - [Health System Triggers](Player-Health-System#health-system-triggers)
- [TASing](TASing)

## Lua Helper Functions

Throughout the wiki, there are mentions of helper functions provided to the Lua environment used to run all attacks, events, and setups. It uses all [helper functions pre-existing](https://maddie480.ovh/lua-cutscenes-documentation/modules/helper_functions.html) from the Lua Cutscenes mod made by Cruor. [Additional helper functions](Boss-Lua-Helper-Functions) specific to this mod have also been added.

A [small layout](Boss-Lua-Helper-Functions-Layout) with hyperlinks to each of these functions is also provided.

## Disclaimer

Currently, I have referenced and used code from Ricky06's Conqueror's Peak, Cruor's LuaCutscenes, and IsaGoodFriend's BadelineFollower, all of which either have their code under license or have explicitly allowed me to do code reference and copying. All other code is original or from Vanilla Celeste.
