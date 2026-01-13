To improve performance for debug messages when they're not used, you have to check a fake player's score called ``#tbs-<version>.debug_enabled tbs.server_data``. The full command may look something like this:
```mcfunction
execute if score #tbs-v2.0.debug_enabled tbs.server_data matches 1 run tellraw @a[tag=tbs.debug] ["", {text: "[Debug]: ", color: "yellow", bold: true}, {text: " Switch-Lib v2.0 patch-0 loaded!"}]
```
As you can see, this gets clunky very fast so I wrote a small plugin that makes this a lot cleaner

> [!TIP]
> This plugin is now also compatable with ``.bolt`` files

# Config
In your beet config file you must define a prefix and a suffix that are used to construct the final command from just a text component. The format looks like this:<br><br>
<img src="https://theblackswitch.com/assets/images/file_structure/json_object.png" style="image-rendering: pixelated"> **meta**: the beet config's meta<br>
┗ <img src="https://theblackswitch.com/assets/images/file_structure/json_object.png" style="image-rendering: pixelated"> **debug_lines**<br>
&emsp;┣ <img src="https://theblackswitch.com/assets/images/file_structure/json_string.png" style="image-rendering: pixelated"> **prefix**: the part of the desired command before the debug text component<br>
&emsp;┗ <img src="https://theblackswitch.com/assets/images/file_structure/json_string.png" style="image-rendering: pixelated"> **suffix**: the part of the desired command after the debug text component<br>

# Usage
To use it inside of your datapack, you can simply write
```mcfunction
@debug << <any_text_component>
```

this will for example look like:
```mcfunction
@debug << [{"text":"Scoreboard changed to value: "},{"score":{"name":"@s", "objective":"example_score"}}]
```