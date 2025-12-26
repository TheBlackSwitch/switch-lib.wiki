The player ID system is useful for linking entities with a player. Each player will be assigned a unique player id when they join.

# Usage

Each player has a unique ID stored in the scoreboard ``tbs.ID``.

You can check if a player's ID score matches the score of a fake player called ``#search`` using a predicate:
```mcfunction
execute if predicate theblackswitch:<version>/<patch>/player_id/matches_search run ...
```

# Examples

## apply damage by a player as the attacker
**damage_by_player.mcfunction** (runs as the attacking player at their location):
```mcfunction
scoreboard players operation #search tbs.ID = @s tbs.ID
$execute as @e[distance=..5] run damage @s $(10) minecraft:player_attack by @a[predicate=theblackswitch:v2.0/patch-0/player_id/matches_search,limit=1]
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

tp @s @a[predicate=theblackswitch:v2.0/patch-0/player_id/matches_search
```

# Enabling

**This feature is enabled by default**

