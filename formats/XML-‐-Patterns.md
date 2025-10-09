The file required to provide the patterns structure and order for a Boss. It follows a specific format, and this page defines the various types of nodes that can be given to create custom patterns with high customizability.

The entirety of the contents must be inside a `Patterns` node. This file is required and at least one node must exist within the parent node. There can be as many `Pattern`, `Random`, or `Event` nodes inside, but there must be at least 1 in general of any kind.

### Example

This XML file uses the format of the following example:

```xml
<Patterns>
    <!--The following patterns are only examples of how to set this up.
    Most have comments to detail certain aspects of them.
    Explanation is found below.-->

    <!--Deterministic Looping Pattern-->
    <Pattern> <!--This is pattern 0-->
        <Wait time="2"/>
        <Attack file="third"/>
        <Wait time="2"/>
        <Attack file="first"/>
    </Pattern>

    <!--Deterministic Looping Pattern with Pre-Loop Actions-->
    <Pattern> <!--This is pattern 1-->
        <Wait time="2"/>
        <Attack file="start"/>
        <Loop/>
        <Wait time="2"/>
        <Attack file="first"/>
    </Pattern>

    <!--Deterministic Limited Loops Pattern-->
    <Pattern repeat="4" goto="3"> <!--This is pattern 3-->
        <Attack file="fourth"/>
        <Wait time="4"/>
        <Attack file="first"/>
        <Wait time="4"/>
        <Attack file="scream"/>
        <Wait time="4"/>
    </Pattern>
    
    <Pattern goto="3">
        <Wait time="1"/>
        <Attack file="second"/>
        <Wait time="2.6"/>
    </Pattern>

    <Pattern repeat="3">
        <Attack file="bullets"/>
        <Wait time="2.6"/>
    </Pattern>

    <!--Deterministic Bounded Loops Pattern-->
    <Pattern minRepeat="2" repeat="4" goto="3">
        <Attack file="fourth"/>
        <Wait time="1"/>
        <Attack file="fifth"/>
        <Wait time="4"/>
    </Pattern>

    <!--Deterministic Looping Until Player is in a Given Position Pattern-->
    <Pattern width="100" height="100" x="20" y="20" goto="1">
        <Attack file="first"/>
        <Wait time="3.6"/>
        <Attack file="third"/>
        <Wait time="4.5"/>
    </Pattern>

    <Pattern width="50" height="50" goto="4">
        <Attack file="first"/>
        <Wait time="3.6"/>
        <Attack file="third"/>
        <Wait time="4.5"/>
    </Pattern>

    <!--Boss Event Cutscenes-->
    <Event file="initialScreech_M" goto="2">

    <Event file="middleScreech_A">

    <!--Random order Pattern-->
    <Random>
        <Attack file="first" wait="2"/>
        <Attack file="second" wait="1" weight="3"/>
        <Attack file="third" wait="2"/>
        <Attack file="fourth" wait="0.6" weight="2"/>
    </Random>

    <!--Random Bounded Attacks Pattern-->
    <Random minRepeat="3" repeat="10">
        <Attack file="first" wait="2"/>
        <Attack file="second" wait="1"/>
        <Attack file="third" wait="2"/>
        <Attack file="fourth" wait="0.6"/>
    </Random>

    <!--Random Looping Until Player is in a Given Position/Limited Attacks Pattern-->
    <Random width="20" height="100" x="20" repeat="7" goto="4">
        <Attack file="first" wait="2"/>
        <Attack file="second" wait="1"/>
        <Attack file="third" wait="2"/>
        <Attack file="fourth" wait="0.6"/>
    </Random>

    <!--Optionally more Patterns (...)-->
</Patterns>
```

## Nodes

- `Pattern` nodes delimit any deterministic set of Actions that will always be performed in the same order.
- `Random` nodes delimit any set of Actions that will have no set order.
- `Event` nodes are used to have actual cutscenes in the middle of a fight, between attack patterns.

All nodes in the file are stored in the same order as they are in the file, and are indexed as such as well, inside an index-0 array (meaning that the first Pattern provided is index 0).

All nodes may have the following two optional attributes:

- `name`: Provides a simple way to find/switch to a specific pattern without relying on its node index.
- `goto`: Indicates the next node this node will go to whenever its execution ends. Its value can be the node index or the value of the node's `name` attribute, if any.
  - Not providing this attribute will start the next node in index order (e.g., node 1 will go to node 2)

Any node here will naturally execute indefinitely, except for Events. No pattern will interrupt itself, unless it's by loop count or the player being in the specified region. Any Pattern can be manually interrupted within an executed lua file, usually the Boss's Collision logic functions.

### Pattern & Random

`Pattern` and `Random` nodes can have different attributes to make them end in different ways.

- `repeat`: If provided, the Pattern will loop however many times as specified in `repeat`. A value of 0 will run the Pattern once from top to bottom and then go to the given pattern. A value of 1 will execute twice and then run. It is defined as how many _additional_ loops will run until it ends.
  - If a `goto` and no `repeat` attributes are given is the same as giving `repeat` with value 0.
- `minRepeat`: Works the same way as `repeat`.
  - If either `repeat` or `minRepeat` is not provided, it will default to the value of the one provided.
  - If both are provided, the Pattern will run at least `minRepeat` loops and at most `repeat` loops, with a 50% chance of ending at every loop end.
  - If `minRepeat` is larger than `repeat`, only the `minRepeat` will take effect.
- `width`, `height`, `x`, and `y`: Any combination of these attributes will delimit a rectangle at the given position which will stop the loop whenever the Player enters this collider.
  - The coordinates for the `x` and `y` attributes are room coordinates.
  - If either `width` or `height` are missing, the Hitbox will not be created.
  - If `x` or `y` are missing, they will default to 0.

If no attributes are defined, then the Pattern will loop indefinitely unless manually interrupted as dictated by the Boss's setup.

For `Random` nodes, `repeat` and `minRepeat` don't count the number of loops, but of individual attack execution, or attack nodes used.

### Action Nodes

`Attack` nodes signify the Boss will perform an Attack. These nodes require a `file` attribute, which determines the file that will be executed for the attack. The `file` attribute **must not** contain the `.lua` extension and must match the name of a `.lua` file inside the subdirectory provided.

#### Pattern

If within a `Pattern` node, an two additional node types exist.

`Wait` nodes signify the Boss will not do anything during a time. These nodes require a `time` attribute, which determines the wait time.

`Loop` nodes can only be used once inside a `Pattern` node, and they delimit the Pattern's loop. If provided, everything above it (between the `Pattern` or other `Loop` node and itself) will execute once, when the pattern begins, and everything below it will execute with whatever loop logic is provided in the `Pattern` node attributes. If more than one exists inside the same `Pattern` node, every attack or wait node before additional ones will be ignored. If not provided, all actions inside the parent node will be part of the pattern execution loop. By adding a node, you're essentially moving where the `while (true)` statement to that line.

#### Random

If within a `Random` node, due to the lack of order, `Wait` nodes are combined into `Attack` nodes, meaning these nodes must both the `file` and `time` attributes. `Wait` nodes are not accepted inside `Random` patterns because otherwise attacks would execute back to back with no pause in between them, or execute multiple waits back to back. Therefore, each node inside this one has to provide its own post-execution wait time.

Additionally, `Attack` nodes may define a `weight` attribute. If one is given, that number of copies of the same Attack node will be included in the list that the random selector chooses a node from. Higher weights will make a given node more likely to be chosen. Not providing this attribute is the same as providing it with a value of 1.

---

### Event

`Event` nodes combine the node format with `Attack` nodes, meaning it must have a `file` attribute and optional `name` and `goto` attributes.
