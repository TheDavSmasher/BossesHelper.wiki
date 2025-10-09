The file required to give a Boss its hitboxes and hurtboxes and other colliders, and requires a special format, and this page also defines the types of nodes that are expected to be given to achieve a certain result.

The entirety of the contents must be inside a `HitboxMetadata` node. There can be multiple sets of `Hitboxes`, `Hurtboxes`, `Bouncebox`, and `Target` nodes, or none at all.

If no nodes are provided, or no file is provided, the Boss will use all of the default hitboxes as mentioned in each node subsection.

### Example

This XML file uses the format of the following example:

```xml
<HitboxMetadata>
    <!--The following Nodes are only examples of how to set this up.
    Most have comments to detail certain aspects of them.
    Explanation is found below.-->

    <!--Main Hitboxes Node-->
    <Hitboxes>
        <Hitbox width="8" height="8" xOffset="0" yOffset="0"/>
        <Circle radius="16" xOffset="0" yOffset="1"/>
    </Hitboxes>

    <!--Node with tag-->
    <Hitboxes tag="unused">
        <!--Subnodes without all attributes-->
        <Hitbox width="8" yOffset="0"/>
        <Circle/> 
    </Hitboxes>
    <!--Optionally more Sets (...)-->

    <!--Main Hurtboxes Node-->
    <Hurtboxes tag="main">
        <Hitbox width="4" height="4" xOffset="2" yOffset="2"/>
        <Circle radius="12" xOffset="0" yOffset="0"/>
    </Hurtboxes>

    <Hurtboxes tag="other">
        <Hitbox width="4" height="4"/>
        <Circle radius="12" yOffset="2"/>
    </Hurtboxes>
    <!--(...)-->

    <!--Main set of Bouncebox nodes-->
    <Bouncebox width="8" height="6" xOffset="0" yOffset="-16"/> <!--No tag = tag="main"-->
    <Bouncebox width="8" height="6" xOffset="0"/>
    <Bouncebox tag="main" width="8" height="6" xOffset="0"/>

    <!--Set of Bouncebox nodes with tag="secondary"-->
    <Bouncebox tag="secondary" width="8" height="6"/>
    <Bouncebox tag="secondary" width="8" height="6" xOffset="10" yOffset="-16"/>
    <!--(...)-->

    <Target radius="4" xOffset="10" yOffset="-2"/>
    <Target tag="main" radius="4"/>

    <Target tag="other" radius="4" xOffset="10" yOffset="-2"/>
    <!--(...)-->
</HitboxMetadata>
```

## Nodes

- `Hitboxes` are used for collisions with solids and will hold the KillOnContact Player Collider if marked.
- `Hurtboxes` are used specifically for the Boss being hit and applying the correct damage collision logic.
- `Bouncebox` is specifically only used if the Hurt Mode is set to `Head Bounce`, and is the hitbox or hitbox group that must be collided with to bounce.
- `Target` is a Circle hitbox or hitbox group that Badeline Sidekick will track and aim towards whenever it tries to shoot. It will collide only with Badeline Sidekick's Lasers and react accordingly. If there exists more than one Sidekick Target, Badeline will target the closest one.

All nodes can have a `tag` attribute. This attribute is the unique identifier for that node or set of nodes, and is what is used to switch between colliders. Whatever node or set of nodes has `tag="main"` will be set to the Boss when the Level loads. Not providing a `tag` attribute is equivalent to giving it a value of "main".

Each type of node is stored in a different Dictionary, so shared tags between two different types of nodes is acceptable.

### Hitboxes & Hurtboxes

Both `Hitboxes` and `Hurtboxes` can have multiple nodes inside, comprised of `Hitbox` and `Circle` nodes, representing Rectangular Hitboxes or Circle Hitboxes, respectively.

As each group defines the group of colliders for that set, `tag` values may not be repeated within the type of node.

If no `Hitboxes` node is provided in the file, the Boss will use a default Hitbox of the dimensions and position of the Boss's Sprite, aligned with the sprite's position. The same applies to `Hurtboxes`.

### Hitbox & Circle

`Hitbox` nodes can have `width` and `height` attributes. If missing, the attribute will default to 8 (1 tile).

`Circle` nodes can have a `radius` attribute. If missing, it will default to 4 (1 tile diameter).

Both `Hitbox` and `Circle` nodes can also have `xOffset` and `yOffset` attributes. If missing they default to 0.

If no `Bouncebox` node is provided, it will use a default Hitbox of the same width as the Boss's Sprite, height of 6, and aligned to the top of the sprite. If no `Target` node is provided, the Boss will use a default Circle of radius 4 with no offset.

### Bouncebox & Target

`Bouncebox` nodes are restricted to only being Rectangular Hitboxes, so they can have the same attributes as a `Hitbox` subnode. If not provided with a `height` attribute, it will default to 6 instead of 8.

`Target` nodes are restricted to only being Circle Hitboxes, so they can have the same attributes as a `Circle` subnode.

Both `Bouncebox` and `Target` nodes are defined separately, and as such, each node of the same type that shares the same tag value will comprise a set with that tag. For example, two `Bouncebox` nodes are both given `tag="Second"`, then both will be joined under that tag.
