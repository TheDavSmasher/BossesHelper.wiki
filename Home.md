**Current Version**: `1.1.3`

---

This is a helper specifically designed to allow the creation of custom bosses within a Celeste map, fully customizable through input in the map editor or utilizing user-provided .xml and .lua files to execute attacks, cutscenes, and more.

## Layout

- [Boss Setup](#boss-setup)
  - [Basic Setup Entries](#basic-setup-entries)
  - [Custom File Entries](#custom-file-entries)
  - [Other Entries](#other-entries)
- [Lua Helper Functions](#lua-helper-functions)
- [File Formats](#file-formats)
  - [Hitbox Metadata](#hitbox-metadata)
  - [Patterns](#patterns)
  - [Attacks](#attacks)
  - [Events](#events)
  - [Functions](#functions)
- [Helper Objects and Components](#helper-objects-and-components)
- [Boss Health Bar](#boss-health-bar)
  - [Countdown](#countdown)
  - [Health Icons](#health-icons)
  - [Shrinking Bar](#shrinking-bar)
- [Player Health System](#player-health-system)
  - [Setup Entries](#setup-entries)
  - [Health Bar Entries](#health-bar-entries)
  - [Health System Triggers](#health-system-triggers)
- [TASing](#tasing)
- [Disclaimer](#disclaimer)

## Lua Helper Functions

Throughout the wiki, there are mentions of helper functions provided to the Lua environment used to run all attacks, events, and setups. It uses all [helper functions pre-existing](https://maddie480.ovh/lua-cutscenes-documentation/modules/helper_functions.html) from the Lua Cutscenes mod made by Cruor. [Additional helper functions](boss_helper_functions.md) specific to this mod have also been added.

A [small layout](boss_helper_functions_layout.md) with hyperlinks to each of these functions is also provided.

## Disclaimer

Currently, I have referenced and used code from Ricky06's Conqueror's Peak, Cruor's LuaCutscenes, and IsaGoodFriend's BadelineFollower, all of which either have their code under license or have explicitly allowed me to do code reference and copying. All other code is original or from Vanilla Celeste.
