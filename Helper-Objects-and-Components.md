This Helper also adds a few Entities and Components for ease of use or just general usage.

## Entities

Two accessible entities are included:

- Attack Actor: A generic Entity that subclasses the Actor class and has movement and collision logic.
  - Can be called from [`getNewBasicAttackEntity(params)`](Boss-Lua-Helper-Functions#helpersgetnewbasicattackactor-position-hitboxes-spritename-gravmult1-maxfall90-startcollidabletrue-startsolidcollidabletrue-funconplayerkillplayer-xscale1-yscale1) helper function with these parameters.
- Attack Entity: A generic Entity that can be used for simple disjointed hitboxes.
  - Can be called from [`getNewBasicAttackActor(params)`](Boss-Lua-Helper-Functions#helpersgetnewbasicattackentity-position-hitboxes-spritename-startcollidabletrue-funconplayerkillplayer-xscale1-yscale1) helper function with these parameters.

The entities returned by these functions must be manually added onto the scene.

## Components

Four Components are added with this helper for various usages.

- Entity Chain Component: Can be used to "chain" an entity to another one, so as the Entity this component is added to moves, so will the chained Entity, essentially moving as one.
  - One can be created with the [`getEntityChain()`](Boss-Lua-Helper-Functions#helpersgetentitychain-entity-startchainedtrue-removefalse) helper function.
- Entity Flagger: A Component that will execute a function passed once the given session flag matches the state needed, and if the flag should be reset after used.
  - One can be created with the [`getEntityFlagger()`](Boss-Lua-Helper-Functions#helpersgetentityflagger-flag-funchelpersdestroyentity-statetrue-resetflagtrue) helper function.
- Entity Timer: A Component that will execute a function passed once the timer runs to completion.
  - One can be created with the [`getEntityTimer()`](Boss-Lua-Helper-Functions#helpersgetentitytimer-timer-funchelpersdestroyentity) helper function.
- Entity Checker: A Component that will execute the first function passed every frame until it's return value--which must be a boolean--matches the state needed, and if it should remove itself after such is the case.
  - One can be created with the [`getEntityChecker()`](Boss-Lua-Helper-Functions#helpersgetentitychecker-checker-funchelpersdestroyentity-statetrue-removetrue) helper function.

All components returned by these functions must be added manually to the Entity that they will execute on.

A basic collider can be obtained with the [`getHitbox()`](Boss-Lua-Helper-Functions#helpersgethitbox-width-height-x0-y0) or [`getCircle()`](Boss-Lua-Helper-Functions#helpersgetcircle-radius-x0-y0) helper functions, which can be combined with the [`getColliderList()`](Boss-Lua-Helper-Functions#helpersgetcolliderlist-) function. A basic vector2 object can be obtained with `vector2(x,y)`.
