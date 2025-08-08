This helper now includes a Global Save Point entity alongside a Global Save Point Changer component. This Global Save Point functionality is similar to a save point in a Metroidvania or Souls-like game, where even in different rooms, upon death, will spawn back at the last saved spot.

The Entity containes the following entries:

- Respawn Type: The intro type the player should use when spawning back into the Save Point.
  - Use Old Value will make it so the same intro type as the previously saved-at Save Point will be used.
- Lua File: An Optional Lua file that can be provided for additional logic and functionality when interacting with the Save Point.
- Save Point Sprite: The sprite this Save Point should use.

The node provided with the placement will try to find the closest Spawn Point to it and use that spawn point. If there's no spawn point set within 10 tiles (80 px) of the node, the node itself will be used as the spawn point.

An additional entity and trigger are provided for more automatic save points.

- Auto Save Point Set: This entity acts the same way a Global Save Point would work, except the save point is set immediately upon being added upon the scene. This entity is useful for map start save points or points where save points should be set without the player's direct input.

- Save Point Set Trigger: This will set a save point in the same way an Auto Save Point Set trigger would, but whenever the player enters it instead of instantly when added onto a scene.

## Global Save Point Changer Component

Within this Component is where the main logic and data storage lies. As such, it is added as an export so any entity can become a Save Point.

This component, if used for entities that the mod being used on has full control over and can write code in them, can be used by simply creating one, adding it, and, when desired to be activated, such as being interacted with, the component's `Update` method (or setting `Active` to true) will trigger the Save Point Change. The logic is contained in the `Update` method so, even without having the type of the Component, it can still be activated. Also because of this, its state is naturally inactive, and calling `Update` will also inactivate it once done.

When this component is wanted for other, cross-mod entities, special steps must be taken. A second export is given, `CreateGlobalSavePointOnEntityOnMethod`. This export is responsible for creating the Component, adding it to the Entity passed, and creating an IL Hook on the entity's method specified. The purpose of the IL Hook is so any method call within the given entity can be used to activate this change. This hook only inserts a single call to a delegate that will call `Update` on the first Global Save Point Changer component the entity has, if any. This way, entities such as the Lobby benches or the Metroid inspired teleporters or any other entity can become a Global Save Point.

**Disclaimer**: Other bugs were fixed in the general helper and the IL Hook has not been tested fully. Expect this to be done by next update.
