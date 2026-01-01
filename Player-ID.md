**Available since version 2.0**

The player ID system is useful for linking entities with a player. Each player will be assigned a unique player id when they join. That way you can give entities you want to link the same ID as their linked player.

# Usage

Each player has a unique ID stored in the scoreboard ``tbs.ID``.

To check if a player's ID matches the ID of a fake player, called ``#search`` you can use the following predicate:
```mcfunction
execute if predicate theblackswitch:<version>/<patch>/player_id/match_search run ...
```

# Examples

## apply damage by a player as the attacker
**damage_by_player.mcfunction** (runs as the attacking player at their location):
```mcfunction
scoreboard players operation #search tbs.ID = @s tbs.ID
$execute as @e[distance=..5] run damage @s $(damage) minecraft:player_attack by @a[predicate=theblackswitch:v2.0/patch-0/player_id/match_search,limit=1]
```

## teleport an item display to a player
**summon.mcfunction** (runs as the target player):
```mcfunction
# summon the display
summon item_display ~ ~ ~ {item:{id:"minecraft:stone"},Tags:[special_display,INIT]}

# apply the scoreboard ID to the display
scoreboard players operation #search tbs.ID = @s tbs.ID
execute as @e[type=item_display,tag=special_display,tag=INIT] run scoreboard players operation @s tbs.ID = #search tbs.ID
tag @e[type=item_display,tag=special_display,tag=INIT] remove INIT
```
**tick.mcfunction** (runs as the item display):
```mcfunction
scoreboard players operation #search tbs.ID = @s tbs.ID

tp @s @a[predicate=theblackswitch:v2.0/patch-0/player_id/match_search]
```

# Enabling

**This feature is enabled by default**

