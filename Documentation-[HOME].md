# 🖥️ Developer Documentation:

This is the documentation for the developers that want to integrate my datapack library to further boost their datapack coding.

# 📄 Table of contents
 - [Movement Predicates](https://github.com/TheBlackSwitch/switch-lib/wiki/Documentation-%5BHOME%5D#movement-predicates)

# ✨ Features:

## Movement predicates:

The movement predicates are predicates can be used to detect when the player is pressing certain movement keys. It currently provides the following movement checks:
- backward_left
- backward_right
- backward
- forward_left
- forward_right
- forward
- jump
- left
- none
- right
- sneak
- sprint

### Usage:
```mcfunction
execute if predicate theblackswitch:<version>/movement/<movement_check>
```
for example
```mcfunction
execute if predicate theblackswitch:v2.0/movement/forward_left
```

## player ID system

This system gives each player a unique score ID, this is useful for linking entities with their player

### Usage:
the id is stored in the scoreboard ``tbs.2.0.ID``

you can put an ID in the ``#search`` fake player