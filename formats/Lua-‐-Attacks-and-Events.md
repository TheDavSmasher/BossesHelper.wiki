These files are the ones repeated the most when developing a Boss to create its custom attacks and possible events and cutscenes. These two files share a similar format and hence are documented in the same page.

## Attacks

Every Lua file inside the Attacks subdirectory should use the following format:

```lua
function onBegin()
    --Your code here
end
```

An `onBegin()` function must be provided, which holds the code the attack will execute. Given that it's also its own files, any number of local functions can be defined and used within the function. Each file is provided with a reference to the `player`, the Boss's ID under `bossID`, the Boss's `puppet`, and multiple controller delegate functions under `boss`, as well as access to all regular helper functions.

## Events

Every Lua file inside the Events subdirectory should use the following format:

```lua
function onBegin()
    --Your code here
end

function onEnd(level, wasSkipped) --optional
    --Your code here
end
```

An `onBegin()` function must be provided, which holds the code the cutscene will execute. Given that it's also its own files, any number of local functions can be defined and used within the function. Each file is provided with a reference to the `player`, the Boss's ID under `bossID`, the Boss's `puppet`, the Event file itself under `cutsceneEntity`, a couple of Delegate functions in `boss`, and access to all regular helper functions. An `onEnd(level, wasSkipped)` function is not required but is recommended for handling cleanup and cutscene skipping logic. These files follow the same rule as the LuaCutscenes helper from Cruor. Events, like Cutscenes, are Skippable by default.
