Welcome to the switch-lib documentation. Here you can find short refrences and examples on how to interact with the features of my datapack

# 📈using the features
  For performance reasons these features aren't enabled by default. You can enable them by running ``#theblackswitch:<version>/<feature>/enable`` or by running one of the functions added by this feature

# 📎Vscode snippets:
  I've added **vscode snippets** for almost **all** the **features** so you can for example, easily import a motion check predicate in your code.
  You'll find them in the ``.vscode`` folder in this repo. To apply them to your vscode workspace, make a ``.vscode`` folder in your **root workspace folder** and place the snippets file in there. Now you can use them just start typing the feature you want

# 🏷️Versioning:
  The datapack uses [semantic versioning](https://semver.org): major.minor.patch:
  - The **major** increases for every complete **re-write** or **big changes** that require attention (this number makes you feel bad when it increases)
  - The **minor** increases for **breaking changes** that are not backwards compatable or **new features** (this number makes you feel excited when it increases)
  - The **patch** increases for **bug fixes** or **optimizations** that are backwards compatable (This number silently increases without you noticing)

  When **multiple datapacks** include this library, they can all **depend** on **different versions** of the datapack or **start overriding** each other. To solve this this datapack uses a **custom version resolution** inspired on [lantern load's version resolution](https://lanternmc.com/docs/05-00-version-resolution) It first loads **loads** each **major.minor version seporately** without interference (even tags and scores have a different namespace). **Within** these **versions**, the datapack automatically **loads** the **latest patch** version it can find, this way it's as stable / optimized as it can without causing compatability issues.

# 📄documentation:
 - [Movement Predicates](https://github.com/TheBlackSwitch/switch-lib/wiki/movement-predicates)
 - [Player ID System](https://github.com/TheBlackSwitch/switch-lib/wiki/player-id)
 - [Scoreboard Slowtick](https://github.com/TheBlackSwitch/switch-lib/wiki/slow-tick)
 - [Player Storage](https://github.com/TheBlackSwitch/switch-lib/wiki/player-storage)
 - [Screen Overlay](https://github.com/TheBlackSwitch/switch-lib/wiki/overlay)
 - [Movement Easing](https://github.com/TheBlackSwitch/switch-lib/wiki/easing)
 - [Random Predicates](https://github.com/TheBlackSwitch/switch-lib/wiki/random-predicates)
 - [Newtonian Sqrt Approximation](https://github.com/TheBlackSwitch/switch-lib/wiki/math#sqrt)
 - [Useful Tags](https://github.com/TheBlackSwitch/switch-lib/wiki/tags)
 - [Useful Scoreboards](https://github.com/TheBlackSwitch/switch-lib/wiki/scoreboards)

# 🪲Debugging
If you need some debug info, you can add the tag ``tbs.debug`` to yourself. This will log all debug to your chat once you've reloaded.

# 🤝Contributing
If you're missing some features or you just want to help improve this library, feel free to contribute as long as you follow our contribution guidelines:
 1. A feature that includes a tick function should be disabled by default and have an enable function
 2. Use [smithed's datapack conventions](https://docs.smithed.dev/conventions/index.html) (eg. namespacing)
 3. Follow the version resolution for maximum compatability
 4. Optimize as much as possible
 5. When passing arguments to functions, prefer using storages instead of macros
 6. Seporate each feature in an organized folder structure
 7. Place your private functions in a ``z.private`` folder within your feature folder (the z is there to make the function appear at the bottom)
 8. Use function tags when needed instead of functions calling functions
 9. Tags should never override
 10. Tags should always have their values not required
 11. You can (but don't have to) add some debug logging messages. Here is an example ```mcfunction
execute if score #tbs-v2.0.debug_enabled tbs-v2.0.server run tellraw @a[tag=tbs.debug] {"text":"Hello World"}
```
 12. Document your feature

# 👍Check my other stuff
If you find this library useful, maby check out [my other projects](https://theblackswitch.com/) or give me a [small donation](https://buymeacoffee.com/theblackswitch)
