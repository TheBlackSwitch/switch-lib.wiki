This project uses a custom written plugin applied to beet's pipeline in order to make developing easier and cleaner. This python plugin is specially designed to solve version resolution for the library without the developer having to create versioned folders or add version numbers to refrences. 

It will do all of this automatically under the hood and has a couple of features. A simple version number in beet's config controls all the names of these folders and refrences when updating, so we can focus our time on updating features instead of updating version numbers.

> [!WARNING]
> As of now, the plugin isn't compatable (yet) with bolt generated files. This also includes using bolt to generate files in mcfunction files!.

# 📄Automatic File Versioning
When multiple instances of the datapack are loading, it's possible for versions to start overriding files from eachother. To solve this, we put all files in a folder containing the version, so ``theblackswitch:v2.0/patch-0/tick`` instead of ``theblackswitch:tick``. This can become tedious and confusing very quickly. 

This plugin solves the issue by doing it for you! Each file in your main namespace folder (indicated by the id field in your beet config file) will get moved to a version folder. This folder is determined by the semantic version number written in the beet.json or beet.yml config. 
> [!NOTE]
> Tag files will only be moved to a major.minor folder and will not contain the patch whilst other files will also be moved to a patch sub-folder.

Sometimes you do not want to resolve a file to a versioned folder. This can be done by adding ``@noresolve`` anywhere in a function file or by adding ``"resolve":false`` to a json file.

# ⛓️Automatic Refrence Versioning
A problem with moving files around is that now any refrence will become invalid.

To solve this, the plugin automatically resolves these refrences too! It even checks if the file should actually be resolved and resolves it accordingly.

Now let's say you want to force a refrence to stay as-is, this is also possible, just add ``$@$`` after the namespace. For example:
```mcfunction
execute if function theblackswitch:a_very_special/refrence
execute if function theblackswitch$@$:do_not_resolve_this/refrence
```
may become (depending on the version number)
```mcfunction
execute if function theblackswitch:v2.0/patch-0/a_very_special/refrence
execute if function theblackswitch:do_not_resolve_this/refrence
```

# ✅Function and Advancement Version Verification
When having multiple library instances, it's best to check in every function and advancement, if it's part of the latest patch. That way we always load the latest bug fixes possible whilst maintaining maximum compatability. 

Because you should normally do this in most functions, this plugin always adds this automatically at the top of the function or as a condition in advancements. The exact command or condition can be configured in your beet config file under the following path:<br><br>
<img src="https://theblackswitch.com/assets/images/file_structure/json_object.png" style="image-rendering: pixelated"> **meta**<br>
┗ <img src="https://theblackswitch.com/assets/images/file_structure/json_object.png" style="image-rendering: pixelated"> **version_control**<br>
&emsp;┗ <img src="https://theblackswitch.com/assets/images/file_structure/json_object.png" style="image-rendering: pixelated"> **veryfy_version**<br>
&emsp;&emsp;┣ <img src="https://theblackswitch.com/assets/images/file_structure/json_string.png" style="image-rendering: pixelated"> **function**: the command used to check the version in a function<br>
&emsp;&emsp;┗ <img src="https://theblackswitch.com/assets/images/file_structure/json_string.png" style="image-rendering: pixelated"> **advancement**: settings for version check in advancements<br>
&emsp;&emsp;&emsp;┣ <img src="https://theblackswitch.com/assets/images/file_structure/json_string.png" style="image-rendering: pixelated"> **score_holder**: the score holder that should contain the version<br>
&emsp;&emsp;&emsp;┣ <img src="https://theblackswitch.com/assets/images/file_structure/json_string.png" style="image-rendering: pixelated"> **objective**: the scoreboard objective<br>
&emsp;&emsp;&emsp;┗ <img src="https://theblackswitch.com/assets/images/file_structure/json_bool.png" style="image-rendering: pixelated"> **enabled**: if version check in advancements should be enabled<br>

Sometimes there are cases where you want to be sure to reset something from an older version (like for example a tick schedule) this can be done by delaying the version verification of a function. To do this insert ``@verify`` in your function. The function will be version checked at this position, meaning everything before this attribute will always run even if the function is an older patch.

Here is an example: 
```mcfunction
# if the tick function is still running, reset it and evaluate if this is still the latest version
schedule clear theblackswitch:tick

@verify # verify the function's version here (instead of standard at the top) everything after this runs only for the newest instance
```

In some cases you do not want to verify the function or advancement version at all. For example in the ``check_patch`` function itself because this will create an infinite loop. To solve this problem you can add ``@noverify``anywhere in the function or add ``"verify": false`` to any advancement in the root object

# 🏷️Version aliases
Let's say you want to index a tag or objective with the version number. Hardcoding this in and changing this every update is lame so I added version aliases:
- ``$version$``: will get replaced with the current ``v(major).(minor)`` version (which increases bewtween breaking changes)
- ``$patch$``: will get replaced with the current ``patch-(patch_nbr)`` version (which increases between compatable fixes)
- ``$patch-number$``: will get replaced with the current patch number
