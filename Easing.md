**Available since version 2.0**

The movement easing API is used to slowly interpolate any entity between positions and rotations. This can be useful when for example making dynamic animations that are determined by environmental factors of your minecraft world.

# Usage

## Starting an animation
To apply an animation you can run the commands below and start the animation immediately. Do note however that there will be scoreboard overflows for very big values. Anything within ``3000`` should work normally. If you need higher values, consider splitting the animation into different sections and using the callback to call them sequentially
```mcfunction
data merge storage theblackswitch:easing {<args>}
function #theblackswitch:<version>/easing/init
```
### Arguments:
- <ins>duration</ins>: The time it takes to complete the whole animation in ticks
- <ins>x</ins>: The relative distance in blocks to move in X during the length of the animation
- <ins>y</ins>: The relative distance in blocks to move in Y during the length of the animation
- <ins>z</ins>: The relative distance in blocks to move in Z during the length of the animation
- <ins>yaw</ins>: The relative angle in degrees to rotate yaw during the length of the animation
- <ins>pitch</ins>: The relative angle in degrees to rotate pitch during the length of the animation
- <ins>ease</ins>: The easing function to use, we currently have: linear|ease_in|ease_out|ease_in_out
- <ins>callback</ins>: (Optional) A command to run once the animation is finished

> [!WARNING]
> The arguments will be cleared from the storage by the next tick!

### Context:
This function should run **as** the target entity you want to animate

> [!CAUTION]
>⚠️ **DO NOT KILL THE ENTITY WHILE IT'S ANIMATING**: Stop the animation first and then kill the entity ⚠️

## Stopping an animation
To stop an animation immediately, you can run:
```mcfunction
function #theblackswitch:<version>/easing/stop
```

### Context:
Run this function **as** the target entity

# Examples

## A nice smooth mechanical door opening
This door uses block displays and shulkers<br>
**open.mcfunction** (runs as the door controller entity)
```mcfunction
# Create all arguments for the easing animation
data merge storage theblackswitch:easing {duration:40,x:0,y:0,z:0,yaw:0,pitch:0,ease:"ease_in_out"}

# Get the rotation and size of the door to determine the animation direction
execute if predicate example:facing/north store result storage theblackswitch:easing z double 1 run data get entity @s data.door_size 1.05
execute if predicate example:facing/east store result storage theblackswitch:easing x double -1 run data get entity @s data.door_size 1.05
execute if predicate example:facing/south store result storage theblackswitch:easing z double -1 run data get entity @s data.door_size 1.05
execute if predicate example:facing/west store result storage theblackswitch:easing x double 1 run data get entity @s data.door_size 1.05

# Apply the animation to all entities that are part of this door
execute as @e[tag=example.sliding_door,predicate=example:is_correct_door] run function #theblackswitch:v2.0/easing/init
```

## A cutscene using callbacks for the animation sequence
**cutscene/frame_0.mcfunction**
```mcfunction
data merge storage theblackswitch:easing {duration:40,x:0,y:4,z:0,yaw:0,pitch:-45,ease:"ease_in_out",callback:"function example:cutscene/frame_1"}
function #theblackswitch:V2.0/easing/init
```

**cutscene/frame_1.mcfunction**
```mcfunction
data merge storage theblackswitch:easing {duration:80,x:3,y:0,z:3,yaw:90,pitch:0,ease:"ease_in",callback:"function example:cutscene/frame_2"}
function #theblackswitch:V2.0/easing/init
```

**cutscene/frame_2.mcfunction**
```mcfunction
data merge storage theblackswitch:easing {duration:40,x:-3,y:0,z:3,yaw:90,pitch:0,ease:"linear",callback:"function example:cutscene/frame_3"}
function #theblackswitch:V2.0/easing/init
```

**cutscene/frame_2.mcfunction**
```mcfunction
data merge storage theblackswitch:easing {duration:80,x:-3,y:0,z:-3,yaw:90,pitch:0,ease:"ease_out",callback:"say cutscene finished!"}
function #theblackswitch:V2.0/easing/init
```

PS: I have no idea how this animation looks btw :P

# Enabling
This feature needs to be enabled using:
```mcfunction
function #theblackswitch:v2.0/easing/enable
```

