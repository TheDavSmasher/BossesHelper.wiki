In addition to Bosses, this helper also implements a health System for the player, hooked to the Player's `Die` method. It is implemented with a generalized base for public use. When the Health System is added onto the scene, it starts disabled and must be activated in one of the provided ways explained below.

Due to the nature of the Health System and how it's managed, only one instance of a Health System can exist. If one is added after one already exists, it will simply override its values. Likewise, if a System exists and a new one is provided without any parameters, those values will be kept from the already existing Health System.

## Loenn Placement

### Main Entries

The following entries are provided in Loenn for setting up a Health System.

- Player Health: How many Health Points the player should have.
- Damage Cooldown: How much time must pass before the player is able to take damage again.
- Crush Effect: How the Health System should react when the player is crushed to death.
  - Push Out: The player will take damage and will be pushed out the nearest end of the crusher it can.
  - Solid on Invincible Player: The player will take damage and the crushing solid will become intangible while the Player remains inside of it.
  - Instant Death: The player will lose all Health Points they have and will die instantly, much like Vanilla would act without a Health System.
  - Keep Old Value: The Health System will keep using whatever its old crush effect was.
- Offscreen Effect: How the Health System should react when the player dies due to falling offstage.
  - Bounce Up: The player will take damage and will bounce, similar to what would happen if the Invincibility Assist was turned on.
    - While not fully encompassing with other mods, it still works with Gravity Helper's dying up offstage.
  - Bubble Back: The player will take damage and will be bubbled back to the last safe ground they were on.
    - The Bubble Back works similar to the Bubble of Cassettes or Keys.
    - Last Safe Ground is determined by the player's own `onSafeGround` value.
    - Loading into a level will always store the spawn point position as an initial Safe Ground, just in case there's none around and one is needed.
  - Instant Death: The player will lose all Health Points they have and will die instantly, much like Vanilla would act without a Health System.
  - Keep Old Value: The Health System will keep using whatever its old Offscreen effect was.
- Global Controller: If the Health System controller should stay as a global entity. If marked false, leaving the room or reloading the map in any way will remove it from the scene.
- Global Health: If the player should keep the same health values even across screens. Only really applicable if Global Controller is marked true. Marking this false will refill the Player's health up to the max value when a transition is hit, whereas false will keep the same health values.
- Activation Flag: The flag this Controller should wait for to be true to enable the Health System.
- Apply System Instantly: If the Controller should be active as soon as it is added onto the scene.
- Player Blink: If the player should "blink", representing a visual way to know if the player's damage cooldown is still active.
- Player Stagger: If the player's movement and control should be interrupted when taking damage as the player staggers back from the hit.
- On Damage Function: This takes a path to a Lua file, whose `onDamage()` method will execute every time the player takes damage.
  - Make sure your main code is inside the `function onDamage() ... end` block.

### Health Bar Entries

The Health System is accompanied by a Health Bar, which is the other half of the entries and only encompasses the visual side of the Health System.

- Health Icon: The sprite each Health Point icon should use.
- Health Icon Create Anim: The animation each of the icons' sprites should use when created.
- Health Icon Remove Anim: The animation each of the icons' sprites should use when a Health Point is lost.
- Health Icon Screen X: The X coordinates on the screen where the Health Bar will start.
- Health Icon Screen Y: The Y coordinates on the screen where the Health Bar will start.
- Health Icon Scale X: Each Health Icon's Sprite's X scale.
- Health Icon Scale Y: Each Health Icon's Sprite's Y scale.
- Health Icon Separation: How much distance is between each Health Icon. This distance is measured from any two Icon's left side, so this value should include the sprite's width if no overlap is desired.
- Start Visible: If the Health Bar should start being visible when added onto the scene.

## Health System Triggers

Alongside the Controller, the Health System comes with three triggers.

### Add Health System Trigger

This can be used to add an instance of a Health System, and works the exact same way as adding the Controller would, except it's delegated to be added onto the scene when entering the Trigger.

The Loenn Placement of the Trigger is exactly the same as that of the System itself, with the additions of the trigger size and position.

### Enable Health Trigger

This trigger can be used to toggle the Enabled state of the existing Health System.

The same trigger can instead be used to pause the existing Health System, where pausing simply toggles the internal entities to be inactive, whereas enabled state will remove entities from the scene entirely.

### Health System Enabled-Zone Trigger

A variation on the Enable Health Trigger that manages the enabled or pause state only within the are of the trigger.

This allows to have areas with a health system where outside of the area is maintained without one, or viceversa.

### Recover Health Trigger

This can be used as a quick simple way to recover some hit points for the player. `Only Once` will remove the trigger once entered, and `Permanent` will make it so that the trigger doesn't load again.

### Visibility Trigger

This can be used to toggle the Visible state of the Player's Health Bar.

## Safe Ground

Due to the fact that the Player's last Safe Ground is updated every frame the player is standing on safe ground, FlyBack from falling offscreen with the BubbleBack Offscreen mode will return at all times to that last point, regardless of where it is.

Two entities are provided to handle when the Player's Last Safe Ground should and shouldn't be updated.

### Update Safe Blocker

This entity prevents the player's last safe ground from being updated. Changing spawnpoint will still, however, update this, because save points are considered universal safe ground for the purposes of this.

### Update Safe Unblocker

This entity will remove any active Blockers.

## Replacing/Updating a Health System

In order to replace or update an existing Health System, it's as simple as adding a new one onto the scene. This can be done with either a direct Loenn placement or adding one through the trigger, or even done manually.

Any values provided in the Loenn placements will override those of the existing System. If a specific value is not provided, the pre-existing value for that entry will be kept. This makes it so updating a single value of the health system only requires that single entry to be given, and everything not provided will be taken from the existing system.

If a system replacement entry (one with missing entries) that is added without an existing system will simply use default values for entries not provided.
