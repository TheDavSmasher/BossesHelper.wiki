These two entities are provided to create simple additions to bosses, such as disjointed hitboxes, projectiles, position anchors, or moving sprites.

The two entities have a similar structure and accomplish only what they need to.

While the entities can be constructed manually and created by calling their C# constructors, they both have a helper function which act as shortcuts to these constructors. As such, they have a similar signature, and more information from these classes can be obtained from these constructors.

## Attack Entity

This class subclasses Entity and provides basic additional functionality.

These entities are mostly useful to hold static disjointed hitboxes.

It contains the following additional public fields and properties:

- **Sprite**: The Sprite added to this entity, if any. It's never null.

It also contains the following additional internal functionality, or that are set only once:

- **PlayerCollider**: A collider which collides with the Player, and executes a Lua Function on collision.

It contains the following additional public methods:

- **PlayAnim**: Shortcut method to play an animation on `Sprite` or log a Warning if it fails.
- **SetCollisionActive**: Shortcut method to change the entity's `Collidable` field.

**Helper Function**: [`getNewBasicAttackEntity()`](Boss-Lua-Helper-Functions#helpersgetnewbasicattackentity-position-hitboxes-spritename-startcollidabletrue-funconplayerkillplayer-xscale1-yscale1)

## Attack Actor

This class subclasses Actor and provides additional movement and collision logic. All fields, methods, and functionality included in Attack Entity are included in Attack Actor.

These actors are mostly useful to create projectiles or moving hitboxes.

It contains the following additional public fields and properties:

- **Speed**: A Vector2, used to move the actor each frame.
- **SolidCollidable**: A boolean, used to toggle if the actor can collide with solids. To collide with other Entities, use `Collidable`.
- **Grounded**: A boolean, describing if the actor is currently touching any ground surface and not moving upwards.
- **GravityMult**: A float, representing the current gravity multiplier, which changes the Speed's Y component each frame. The gravity constant is `900`, just like Player.

It also contains the following additional internal functionality, or that are set only once:

- **Max Fall**: The highest value the Speed's Y component will reach naturally due to gravity.
  - Note: This speed can be surpassed manually through attack code, and this only affects speed if left alone.

It contains the following additional public methods:

- **SetSolidCollisionActive**: Shortcut method to change the actor's `SolidCollidable` field.
- **SetEffectiveGravityMult**: Method to change the actor's `GravityMult` property.

**Helper Function**: [`getNewBasicAttackActor()`](Boss-Lua-Helper-Functions#helpersgetnewbasicattackactor-position-hitboxes-spritename-gravmult1-maxfall90-startcollidabletrue-startsolidcollidabletrue-funconplayerkillplayer-xscale1-yscale1)
