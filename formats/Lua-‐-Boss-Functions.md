This format is set apart for the "setup" file defined in the Loenn Placement and will allow certain functions to run before the boss begins executing on scene and defines certain functions that will try to be called on certain "Hurt Modes" on collision.

## Functions

This Lua file should follow the following format:

```lua
--- All of these functions are optional by definition, but make sure to include the ones that are necessary for the specific boss.

function onContact()
    --Your code here
end

function onDash()
    --Your code here
end

function onBounce()
    --Your code here
end

function onLaser()
    --Your code here
end

function onHit()
    --Your code here
end

function setup()
    --Your code here
end
```

This file contains all code that will execute arbitrarily to the Boss either at the start of the scene or when collided with.

The functions `onContact()`, `onDash()`, `onBounce()`, and `onLaser()` will each execute separately when the Boss's Hurtbox is collided with, depending on the Hurt Mode: `onContact()` for Player Contact, `onDash()` for Player Dash, `onBounce()` for Head Bounce, and `onLaser()` for Sidekick Attack, respectively. The function `onHit()` is a more generalized function and will be called if no specific method is provided. For example, if Hurt Mode Player Dash is used and the given file has no `onDash()` function, it will call `onHit()` instead. If no `onHit()` function is provided there either, then no code will be executed on collision with the Boss.

These collision functions are essential to fight logic, as it is where the user must specify if the Boss takes damage if the current pattern should be interrupted, if it should wait for the current attack to end, and if a new attack pattern should start. Lua helper functions are provided for each of these necessities through delegates.

The `setup()` function will be called during load time **before the scene starts**. (If any function is called directly within the `setup()` function that requires the scene, this wil fail. Either do so in an Attack/Event or in a function added with [`addConstantBackgroundCoroutine()`](Bosser-Helper-‐-Lua-Helper-Functions#helpersaddconstantbackgroundcoroutine-func-).) It can be used to give the Boss additional components, sprites, or starting values. This function is not necessary. If the Hurt Mode was set to Custom, it's highly encouraged to add this file, since otherwise the Boss cannot be hurt. This function will still be called regardless of Hurt Mode, though.

All functions in this file are provided with a reference to the `player`, the Boss's ID under `bossID`, the Boss's `puppet`, and multiple controller delegate functions under `boss`, as well as access to all regular helper functions. The delegates provided here are different from the ones provided for Attacks, as explained in the Helper functions file.
