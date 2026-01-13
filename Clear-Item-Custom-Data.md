**Available since version 2.0**

This library also adds some useful custom data you can add to your item inorder to clear the item if it's in the inventory, hotbar or it's dropped...
This can be utilized for example in custom inventories where you don't want special items to be moved to the inventory.

# Usage
We currently have the follwoing custom data tags available:<br>
``tbs.always_clear:true``: always clear the item when in any inventory slot (incl. armor)<br>
``tbs.clear_inventory:true``: clear the item from any inventory slot (excl. hotbar or armor)<br>
``tbs.clear_hotbar:true``: clear the item from any hotbar slot (incl. offhand)<br>
``tbs.clear_armor:true``: clear the item from any armor slot<br>
``tbs.clear_when_dropped:true``: clear the item when it's in it's dropped entity form<br>
``tbs.clear_misc:true``: clear the item from any misc slots. This includes:
- player.cursor
- player.crafting.0-3
- saddle
- armor.body

# Examples
```mcfunction
# a dummy item in a custom gui
item replace block ~ ~ ~ container.0 with minecraft:barrier[!minecraft:food,minecraft:item_name={"text":"Invalid","color":"red"},minecraft:custom_data={"tbs.always_clear":true}]
```

# Enabling
This feature should be enabled using the function ``#theblackswitch:<version>/clear_item/enable``