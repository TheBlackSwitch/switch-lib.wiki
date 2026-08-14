This page will contain a nice overview of all changes and new features added to the library.

<br><br>

# v2.0 patch-4 (14/08/2026)
**Small Features**
- add 0% chance predicate
- add 100% chance predicate

<br><br>

# v2.0 patch-3 (17/06/2026)
- update to 26.2

<br><br>

# v2.0 patch-2 (29/03/2026)
**Small Features**
- Added a new [loaded module](/TheBlackSwitch/switch-lib/wiki/Loaded-Packs). This module can be useful when migrating data between datapack versions

**Bug fixes**
- Fixed a critical issue with the player ID system again. **THIS IS A BREAKING CHANGE IN SOME CASES SADLY ENOUGH**

<br><br>

# v2.0 patch-1 (11/02/2026)
**Small Features**
- Added new events: 
    - block_placed => when an item is used on a block
    - init_player => runs once when the player joins the game or when the library updates
    - inventory_changed => runs every time the inventory data changes or a player opens a chest

**Bug fixes**
- Fixed a critical issue with the player ID system that would generate a new player ID every new switch lib update. Luckly I've fixed this right in time so this should have no consequences
- Fixed an issue with overlays where the data isn't initialized correctly causing all uninitialized players to get all overlays from other players
- Fixed a crash due to copper armor not existing prior to 1.21.9

<br><br>
# v2.0 patch-0 (10/01/2026)
Initial release

<br><br>