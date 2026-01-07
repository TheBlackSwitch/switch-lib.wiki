Screen overlays are useful to pass data to the user in a stylish manner. As a result, this library contains a very extensive API for that.

# Usage
In this library, overlays work much like attributes. You create one with an ID and then you use that ID to modify or remove it. This allows for more optimized code for each specific use-case.

## Creating an overlay
To create an overlay you can run store your arguments in the storage ``theblackswitch:overlay`` and run the function as the target player:
```mcfunction
data merge storage theblackswitch:overlay {<args>}
function #theblackswitch:<version>/overlay/add
```

### Arguments:
- <ins>texture</ins>: The overlay texture to apply
- <ins>priority</ins>: The priority of the overlay. One of: persistent|conditional|notification|override (more info [later](#Priority))
- <ins>id</ins>: the id of this overlay, used to refrence it later

Please note that once calling the function, the arguments will be removed from the storage!

### Context:
- Should run as the player which should receive the overlay

## Modifying an overlay
To modify an overlay you can run store your arguments in the storage ``theblackswitch:overlay`` and run the function as the target player:
```mcfunction
data merge storage theblackswitch:overlay {<args>}
function #theblackswitch:<version>/overlay/modify
```

### Arguments:
- <ins>texture</ins>: The replacing overlay texture
- <ins>id</ins>: The id of the overlay to modify

Please note that once calling the function, the arguments will be removed from the storage!

### Context:
- Should run as the player whose overlay should be modified

## Removing an overlay
To remove an overlay you can run store your arguments in the storage ``theblackswitch:overlay`` and run the function as the target player:
```mcfunction
data merge storage theblackswitch:overlay {<args>}
function #theblackswitch:<version>/overlay/remove
```

### Arguments:
- <ins>id</ins>: The id of the overlay to remove

Please note that once calling the function, the arguments will be removed from the storage!

### Context:
- Should run as the player whose overlay should be removed

# Priority
The priority field of an overlay is used to determine which overlays should be shown when multiple datapacks show multiple overlays. The API can show a maximum amount of 4 overlays at once. The list below will show the priorities in descending order so ``notification`` will override ``conditional`` for example.
- ``override``: This is the highest priority and will layer ontop of every other overlay
- ``notification``: This is the second highest priority and is utilized for overlays that are on the screen only for a short period of time. You can think of this for example as a toast popping in and out or a custom damage indicator firing.
- ``conditional``: This is the second lowest priority and is reserved for overlays that may be active for a long time but are only active on a condition. You can compare this for example to a custom 'blindness' overlay in your horror dimension or a freezing effect overlay (much like the vanilla minecraft one)
- ``persistent``: This is the lowest priority and is used for overlays that are always on the screen. This can for example be a custom HUD or background effects

When multiple overlay's have the same priority, the newest overlay will be layered ontop of the older one(s).

# Examples
## A cutscene using an overlay to tell the user that it's a cutscene.
**cutscene_start.mcfunction** (runs as all players in the cutscene)
```mcfunction
# show the overlay
data merge storage theblackswitch:overlay {"texture":"example:item/overlay/cutscene","id":"example:cutscene","priority":"conditional"}
function #theblackswitch:v2.0/overlay/add
```

**cutscene_end.mcfunction** (runs as all the players in the cutscene)
```mcfunction
# remove the overlay
data merge storage theblackswitch:overlay {"id":"example:cutscene"}
function #theblackswitch:v2.0/overlay/remove
```

## A cool message toast animation
**message_toast/animation.mcfunction** (runs as the player receiving the message)
```
