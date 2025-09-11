Various components are provided through the Helper to expand what's possible with entities and their state. Each of these components take the state of an entity and do something with that state.

## Entity Chain

This component is designed to keep two separate entities moving together, such that if the entity the Component is added to changes position, the chained entity will move alongside it, separated by the offset.

It contains the following public fields and properties:

- **ChainOffset**: A Vector2, describing the offset from the main entity where the chained entity should be kept at.

It also contains the following internal functionality, or that are set only once:

- **Remove Together**: Whether or not the Chained entity should be removed from the scene if the chain component is removed.

It contains the following public methods:

- **ReconnectChain**: Re-enables the Component to maintain the chain. If the `updateOffset` parameter is true, `ChainOffset` will become the current distance between the main entity and the chained entity; otherwise, will keep its old `ChainOffset`. Only works if Component is inactive.

**Helper Function**: [`getEntityChain()`](boss_helper_functions.md#helpersgetentitychain-entity-startchainedtrue-removefalse)

# State Checkers

The following components take a state it can check every frame and will execute their provided functions whenever their state changes from what's expected.

They contain the following internal functionality, or that are set only once:

- **On State Action**: An Action to execute whenever the state check matches the state required. It will pass the Entity the component is added to as a parameter to the action's invocation.
- **State Required**: What boolean state the state checker must match to execute the action.
- **Remove on Complete**: Whether or not the Component should remove itself after executing its action.

## Entity Flagger

This State Checker component will check the state of a given session flag, and will execute the given function whenever the flag state matches the required state.

Additionally, the option to return the flag to its previous state after the action finishes is given.

Currently, all Entity Flaggers will have `Remove on Complete` as true.

**Helper Function**: [`getEntityFlagger()`](boss_helper_functions.md#helpersgetentityflagger-flag-funchelpersdestroyentity-statetrue-resetflagtrue)

## Entity Timer

This State Checker component will execute its action once the timer runs to completion.

Currently, all Entity Timers will have `Remove on Complete` as true.

**Helper Function**: [`getEntityTimer()`](boss_helper_functions.md#helpersgetentitytimer-timer-funchelpersdestroyentity)

## Entity Checker

This State Checker component will execute the first function passed every frame until it's return value—which must be a boolean—matches the state needed.

**Helper Function**: [`getEntityChecker()`](boss_helper_functions.md#helpersgetentitychecker-checker-funchelpersdestroyentity-statetrue-removetrue)
