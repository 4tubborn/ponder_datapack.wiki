# Scene

## Overview

The scene is technically in another dimension, and player is in spectator mode while spectating an entity.

The scene is recommended to start at `0,0,0` , and extend along `+x` `+y` `+z`.

## Registry

All scenes are stored in `ponder:index scene` command storage, as a list. You can register a new scene with a custom *scene_id*. Within the list, call APIs to play the scene enclosed by `{}`. The datapack will execute each compound sequentially.

Here is an example. You can check available APIs [[here|api]].

```mcfunction
data modify storage ponder:index scene."end_rod" set value [\
    [\
        {type:"show_base_plate_small"},\
        {type:"idle",duration:20},\
        {type:"set_blocks",blocks:[\
            {x:3,y:1,z:1,block_state:{Name:"minecraft:observer",Properties:{facing:"west"}},state:"[facing=west]"},\
        ]},\
        {type:"show_section"},\
    ]\
]
```

### Reload

Add your function to function tag `#ponder:register/scene` to automatically load and reload.

Set `#auto_save` in scoreboard `ponder.const` to `0` to disable automatically reload.

## Trigger

Call the following function to play a scene, where `<scene_id>` needs to be **replaced** by an actual *scene_id*.

```mcfunction
function ponder:process/init/scene {id:<scene_id>}
```

The datapack provides a function tag `#ponder:item` that executes each tick, and you can add your function into this tag in order for continuously detection.
