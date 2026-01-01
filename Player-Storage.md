**Available since version 2.0**

A player storage is useful for storing player specific data that isn't just a number. This uses the player ID as an index in a storage list to store player specific data. If you don't know what a player ID is, please read [player_id system](https://github.com/TheBlackSwitch/switch-lib/wiki/player-id) first.

# Usage

## get
Get data from the player's storage and put it in a result storage. The arguments get passed as a macro (since we aready need one)
```mcfunction
function #theblackswitch:<version>/player_storage/get
```
**Arguments:**
- <ins>player_id</ins>: the id of the player you want to read from
- <ins>path</ins>: the path to read from
- <ins>result</ins>: the storage and path to insert into (eg: ``example:storage result.path``)

## Insert
Get data from the player's storage and put it in any data consumer. The arguments get passed as a macro (since we aready need one)
```mcfunction
function #theblackswitch:<version>/player_storage/insert
```
**Arguments:**
- <ins>player_id</ins>: the id of the player you want to read from
- <ins>path</ins>: the path to read from
- <ins>result</ins>: the result consumer (eg: ``entity @s result.path``)

## Remove
Remove data from the player's storage. The arguments get passed as a macro (since we aready need one)
```mcfunction
function #theblackswitch:<version>/player_storage/remove
```
**Arguments:**
- <ins>player_id</ins>: the id of the player you want to read from
- <ins>path</ins>: the path to remove

## Set value
Store a certain value into the player's storage. The arguments get passed as a macro (since we aready need one)
```mcfunction
function #theblackswitch:<version>/player_storage/set_value
```
**Arguments:**
- <ins>player_id</ins>: the id of the player you want to read from
- <ins>path</ins>: the path to write to
- <ins>value</ins>: the value to write

## Set from
Get data from a source and store it in the player's storage. The arguments get passed as a macro (since we aready need one)
```mcfunction
function #theblackswitch:<version>/player_storage/set_from
```
**Arguments:**
- <ins>player_id</ins>: the id of the player you want to read from
- <ins>path</ins>: the path to read from
- <ins>source</ins>: the source to grab the data from (eg: ``entity @s example.path``)

## Append/prepend value
Append/prepend a certain value to the player's storage. The arguments get passed as a macro (since we aready need one)
```mcfunction
function #theblackswitch:<version>/player_storage/<append|prepend>_value
```
**Arguments:**
- <ins>player_id</ins>: the id of the player you want to read from
- <ins>path</ins>: the path to write to
- <ins>value</ins>: the value to write

## Append/Prepend from
Get data from a source and append/prepend it to the player's storage. The arguments get passed as a macro (since we aready need one)
```mcfunction
function #theblackswitch:<version>/player_storage/<append|prepend>_from
```
**Arguments:**
- <ins>player_id</ins>: the id of the player you want to read from
- <ins>path</ins>: the path to read from
- <ins>source</ins>: the source to grab the data from (eg: ``entity @s example.path``)

# Examples

```mcfunction
# store the offhand slot in the storage
execute store result storage example:temp player_storage.player_id int 1 run scoreboard players get @s tbs.ID
data modify storage example:temp player_storage merge value {"path":"slots.offhand","source":"entity @s equipment.offhand"}
function #theblackswitch:v2.0/player_storage/set_from with storage example:temp player_storage

# insert a new item
item replace entity @s weapon.offhand with minecraft:stone
```
```mcfunction
# restore the offhand slot from the storage
summon chest_minecart ~ ~ ~ {Tags:[temp_minecart]}

# insert the item into the minecart
execute store result storage example:temp player_storage.player_id int 1 run scoreboard players get @s tbs.ID
data modify storage example:temp player_storage merge value {"path":"slots.offhand","result":"entity @e[type=chest_minecart,tag=temp_minecart,limit=1] Items[0]"}
function #theblackswitch:v2.0/player_storage/insert with storage example:temp player_storage

# copy the item from the minecart to the player (since we can't modify player data) and kill the minecart
item replace entity @s weapon.offhand from entity @e[type=chest_minecart,tag=temp_minecart,limit=1] container.0
data remove entity @e[type=chest_minecart,tag=temp_minecart,limit=1] Items
kill @e[type=chest_minecart,tag=temp_minecart,limit=1]
```

# Enabling
**This feature is enabled by default**
