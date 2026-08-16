# (Archived) API

> [!WARNING]
> **This document is archived as of v0.3.3.**
> For newer versions, please directly check the `.mcdoc` files.

> [!CAUTION]
> Don't say I didn't tell you!

Please ensure you have a basic idea about [[scene]] section before you read this section.

You can also check built-in presets in `ponder/function/builtin_preset/scene/`.

## Available APIs

### idle

Wait for ticks.

- `duration` _unsigned int_ : Ticks to wait.

```snbt
{
    type:"idle",
    duration:20
}
```

### show_base_plate_small

Show a small checkerboard-like grid with falling animation

### set_block

Set a block but will not show it, storing into `block_show` list .

- `block` {} :
  - `block_state` {} :
    - `Name` : A block id.
    - (optional) `Properties` {} : A compound that includes specific block properties (block states).
  - `x` , `y` , `z` _unsigned int_ : The position where the block will show.
  - (Optional, but if you write `Properties` , you should also write this) `state` _string_ : A string form of block properties enclosed by `[]`. (the form in command `setblock` )

```snbt
{
    type:"set_block",
    block:{
        block_state:{
            Name:"grass_block",
            Properties:{
                snowy:true
            }
        },
        state:"[snowy=true]",
        x:1,y:1,z:1
    }
}
```

### set_blocks

Set multiple different blocks but will not show them, storing into `block_show` list.

- `blocks` []:
  - {} :
    - `block_state` {} :
      - `Name` : A block ID.
      - (Optional) `Properties` {} : A compound that includes specific block properties (block states).
    - `x` , `y` , `z` _unsigned int_ : The position where the block will show.
    - (Optional, but if you write *Properties* , you should also write this) `state` _string_ : A string form of block properties enclosed by `[]`. (the form in command `setblock` )

```snbt
{
    type:"set_blocks",
    blocks:[
        {x:1,y:1,z:1,block_state:{Name:"grass_block"}},
        {x:1,y:1,z:2,block_state:{Name:"observer",Properties:{facing:"west"}},state:"[facing=west]"}
    ]
}
```

### show_section

Show all blocks at once set by *set_block* and *set_blocks* with animation , and clear all blocks stored `block_show` list .

* Tip: the animation will remain 10 ticks, and during animation, the block is technically not placed to the world.

- (Optional) `direction` (down|up|north|south|west|east): (Default: "down")
  * The direction of animation (the direction that blocks will go to).

### hide_section

Hide and remove selected blocks at once with animation.

> Tip: the animation will remain 7 ticks, and during animation, the block is technically already removed.

- `blocks` []:
  - {}:
    - `x` , `y` , `z` _unsigned int_ : The position where the block will be removed.
- (Optional) `direction` (down|up|north|south|west|east): (Default: "up")
  * The direction of animation (the direction that blocks will go to).

E.G.: Hide block at `2,1,1` with animation going downward.

```snbt
{
    type:"hide_section",
    blocks:[
        {x:2,y:1,z:1}
    ],
    direction:"down"
}
```

### modify_block

Directly modify or set a single block in the world without any animation.

- `x` , `y` , `z` _unsigned int_ : The position where the block will be modified.
- `block` _string_ :

  * \<block_id\>[\<block_properties\>]{\<block_entity\>} The format is the same as arguments after `setblock ~ ~ ~ `.

- `show_particle` _bool_ : (Default: false) Whether show breaking particles.

E.G.: Modify block at `1,1,1` to a upper half of oak door, showing breaking particles.

```snbt
{
    type:"modify_block",
    x:1,y:1,z:1,
    block:"oak_door[half=upper]",
    show_particle:true
}
```

### modify_tile_nbt

Modify a single block entity.

- `x` , `y` , `z` _unsigned int_ : The position where the block entity will be modified.
- `operation` _string_ : The format is the same as arguments after `data modify block ~ ~ ~ `.
- `show_particle` _bool_ : (Default: false) Whether show breaking particles.

E.G. Suppose there is a oak shelf at `1,1,1`. Modify its first slot to be a music disc, without showing breaking particles.

```snbt
{
    type:"modify_tile_nbt",
    x:1,y:1,z:1,
    operation:"Items[] set value {id:\"music_disc_cat\",count:1,Slot:0}"
}
```

### show_text

Show text, which is always facing to player.

- `text` _text component_ : The text will show.
- (Optional) `duration` : (Default: 30) Ticks that the text will remain.
- (Optional) `mode` (offset|top_right) : (Default: offset)

 If mode is *offset* :

- `x` , `y` , `z` _unsigned int_ : The position defines the world position, influencing the visual position in player's view.

 If mode is *top_right* :

* The text will appear at top right in player's view.

```snbt
{
    type:"show_text",
    x:1,y:1,z:2,
    text:{text:"You can change xyz to modify the visual position."},
    duration:100
}
```

```snbt
{
    type:"show_text",
    text:{text:"Text on top right!"},
    duration:40,
    mode:"top_right"
}
```

### show_outline

Show a cuboid outline.

* Tip: Outline does not necessarily align to the block grid.

- `x` , `y` , `z` _unsigned int_ : The position where the outline will show.

- (Optional) `scale` : (Default: [1,1,1], no stretching)

* [\<x\>,\<y\>,\<z\>] Stretching multiplier.

- (Optional) `duration` _unsigned int_ : (Default: 20) Ticks that outline will remain.

- (Optional) `color` : (Default: 0, white)

* Format (choose either):
  * an int value *R* <<16 + *G* <<8 + *B* , where 0 <= *R* , *G* , *B* <= 255.
  * a list [*R* , *G* , *B*], where 0 <= *R* , *G* , *B* <= 1, float value.

### show_control

Show control icons, which are always facing to player.

- `x` , `y` , `z` _unsigned int_ : The position defines the world position, influencing the visual position in player's view.
- (Optional) `duration` _unsigned int_ : (Default: 50) Ticks that control icons will remain.
- (Optional) `right_click` _bool_ : (Default: false) Whether show right click icon.
- (Optional) `middle_click` _bool_ : (Default: false) Whether show middle click icon.
- (Optional) `left_click` _bool_ : (Default: false) Whether show left click icon.
- (Optional) `sprite` _string_ : (Default: not display) Show a sprite, defined as the path of sprite.

E.G.: Show right click, middle click, left click icons and a glass, which is a block sprite.

```snbt
{
    type:"show_control",
    x:1,y:2,z:2,
    right_click:true,
    middle_click:true,
    left_click:true,
    sprite:"block/glass"
}
```

### create_item_entity

Summon a item entity.

>Tip: Summoned item entity will have `ponder.summoned_entity` tag.

- `x` , `y` , `z` _unsigned int_ : The position where the item entity will summon.
- `item` {} : Item stack
  - `id` : Item ID.
  - (Optional) `count` : (Default: 1) Count of item.
  - (Optional) `components` : Item components.

### create_entity

Summon an entity.

>Tip: Summoned entity will have `ponder.summoned_entity` tag.

- `x` , `y` , `z` _unsigned int_ : The position where the item will summon.
- `id` : Entity ID.
- (Optional) `no_ai` : (Default: true) Contorl entity's NoAI NBT, with higher priority than `nbt`.
- (Optional) `nbt` : Define entity's initial NBT.

### remove_entity

Remove an entity without dying animation.

- `selector` : Target selector. The entity/entities will be removed.

E.G.: Remove all entities, including item entities.

```snbt
{
    type:"remove_entity",
    selector:"@e[tag=scene.summoned_entity]"
}
```

### modify_entity

Modify an entity's NBT.

- `selector` : Target selector. The entity/entities will be modified.
- `operation` _string_ : The format is the same as arguments after `data modify entity @s `.

E.G.: Suppose there is only one villager in the scene. Modify it to be a baby villager.

```snbt
{
    type:"modify_entity",
    selector:"@n[type=villager,distance=0..]",operation:"Age set value -24000"
}
```

### run_command

Run any command.

- `run` _string_ : Command.

### rotate_camera

Smoothly rotates the player camera around a center point.

- `x` , `y` , `z` _float_ : The center of rotation.
- `yaw` _float_ : Target yaw angle in degrees (rounded to 2 decimal places).
- `pitch` _float_ : Target pitch angle in degrees (rounded to 2 decimal places).

>Note: the `rotate_camera` will override active `rotate_camera` process.
