I've written a beet plugin that solves the issue of having to change all refrences to my library when updating to a later version. You can find the file in [root/plugins](https://github.com/TheBlackSwitch/switch-lib/tree/beet-v2.0-patch-0/plugins).

The plugin solves the issue by using aliases instead of writing a version directly. These aliases will get replaced on build with the data specified in your beet config file. I've made the plugin very versatile so it can be used for many more applications.

> [tip!]
> This plugin is now also compatable with ``.bolt`` files

# Usage
In your beet config file, you can create a new meta field called ``aliases`` with the following structure:

<img src="https://theblackswitch.com/assets/images/file_structure/json_object.png" style="image-rendering: pixelated"> meta<br>
┗ <img src="https://theblackswitch.com/assets/images/file_structure/json_list.png" style="image-rendering: pixelated"> **aliases**: a list of individual aliases<br>
&emsp;┗ <img src="https://theblackswitch.com/assets/images/file_structure/json_object.png" style="image-rendering: pixelated"> an alias object<br>
&emsp;&emsp;┣ <img src="https://theblackswitch.com/assets/images/file_structure/json_string.png" style="image-rendering: pixelated"> **regex**: a regex used to match the alias<br>
&emsp;&emsp;┣ <img src="https://theblackswitch.com/assets/images/file_structure/json_string.png" style="image-rendering: pixelated"> **replace**: a substitution for all regex matches<br>
&emsp;&emsp;┗ <img src="https://theblackswitch.com/assets/images/file_structure/json_integer.png" style="image-rendering: pixelated"> **count**: *Optional* the max ammount of matches per function line or whole json file