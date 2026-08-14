**Available since version 2.0 patch-1**

> [!WARNING]
> The 0% and 100% predicates are available since 2.0 patch-4

Random predicates are useful to apply an effect or trigger a command by a random chance.

# Usage
```mcfunction
execute if predicate theblackswitch:<version>/<patch>/rand/<chance>
```
Chance here is a value ranging from 0 (0% chance) to 100 (100% chance)

# Examples
```mcfunction
# play a sound with a random chance
execute if score #5 tbs.slow_tick matches 2 if predicate theblackswitch:v2.0/patch-4/rand/80 run playsound minecraft:ui.hud.bubble_pop
```

**This feature is always enabled and accessible**