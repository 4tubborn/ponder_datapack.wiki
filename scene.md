# Scene

## Overview

The scene is technically in a separate dimension where the player is set to spectator mode and spectates an anchor entity.

It is recommended to start building scenes at `0, 0, 0` and extend along the positive axes (`+x`, `+y`, `+z`).

## Get Started

Copy `mcdoc/` folder to your workspace for auto-completion with *Datapack Helper Plus by Spyglass* extension installed on VSCode.

## Registry

All scenes are registered under the `ponder:index` command storage as Compounds containing action lists. You can register a new scene with a custom `<scene_id>`. Within the list, invoke APIs enclosed in `{}` to build the scene timeline. The datapack executes each action compound sequentially.

Below is an example. Check available APIs in the .mcdoc files located in the `mcdoc/` folder

```mcfunction
data modify storage ponder:index scene."end_rod" set value [\
    [\
        {type:"show_base_plate_small"},\
        {type:"idle",duration:20},\
        {type:"set_blocks",blocks:[\
            {pos:[3,1,1],block_state:{Name:"minecraft:observer",Properties:{facing:"west"}},state:"[facing=west]"},\
        ]},\
        {type:"show_section"},\
    ]\
]
```

### Reload

Add your registration function to the `#ponder:register/scene` function tag  to automatically load and reload.

Set `#auto_save` in scoreboard `ponder.const` to `0` to disable automatically reload.

## Trigger

Execute the following function to play a scene, replacing `<scene_id>` with your actual *scene_id*:

```mcfunction
function ponder:process/init/scene {id:<scene_id>}
```

The datapack provides a function tag `#ponder:item` that executes every tick. You can attach your custom logic to this tag to perform continuous trigger detection.
