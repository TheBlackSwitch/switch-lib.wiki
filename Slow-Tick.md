**Available since version 2.0**

A slowtick scoreboard is a scoreboard that loops every *n* ticks. This is useful for running commands only every so often or randomizing particle/playsound command execution. (I'm aware that schedules are more optimized but I prefer this method because it's more readable and the impact isn't that significant). There are also scoreboards that get assigned a random value between 0 and *n*. This is useful for randomizing the execution whilst still keeping an average execution time of **n**

# Usage
The scoreboards use an objective called ``tbs.slow_tick``, currently available slow_ticks are: 
<ins>#2</ins> <ins>#3</ins> <ins>#4</ins> <ins>#5</ins> <ins>#6</ins> <ins>#7</ins> <ins>#8</ins> <ins>#9</ins> <ins>#10</ins> <ins>#18</ins> <ins>#20</ins> <ins>#22</ins> <ins>#32</ins> <ins>#40</ins> <ins>#44</ins> <ins>#60</ins> <ins>#100</ins> <ins>#160</ins>

To execute periodically, check for a score between 1 and *n* (It's best to pick a random one and don't use the same every time, that way you load balence your code a bit so all the heavy work doesn't happen in the same tick and create lag spikes)
```mcfunction
execute if score <slow_tick_n_times> tbs.slow_tick matches <value_between_1_and_n>
```

The random delay scoreboards use an objective called ``tbs.random_delay``, currently available random_delays are:
<ins>#3</ins> <ins>#5</ins> <ins>#10</ins> <ins>#20</ins> <ins>#60</ins> <ins>#160</ins>

To execute randomly every *n* ticks:
```mcfunction
execute if score <slow_tick_n_times> tbs.slow_tick = <random_delay_n_times> tbs.random_delay
```

# Examples
```mcfunction
# only run the expensive nbt check every 3 seconds instead of every tick
execute if score #60 tbs.slow_tick matches 23 as @e[type=#example:tamable,nbt={Tame:1b}] run tag @s add example.tamed

# randomize the sound so it doesn't sound repetetive and sounds as one long sound
execute if score #10 tbs.slow_tick = #10 tbs.random_delay as @a at @s run playsound minecraft:block.beacon.ambient master @s ~ ~ ~ 1 1.2
```

# Enabling

This feature should be enabled by running: 
```mcfunction
function #theblackswitch:<version>/slow_tick/enable
```
