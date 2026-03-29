**Available since v2.0 patch-2**

The loaded packs features can be used to store the current version of a datapack whilst keeping the history of all installed versions of a certain datapack. 

This can be useful for example when introducing a breaking change. You can then use this feature to check if an older version of your datapack was present before and quickly migrate all the old (outdated) data.

# Usage
To start using this feature, you first set your pack version in your load function, after this you can check if older versions where loaded.

## Setting the pack version
To use this feature you can run the "set_pack_id" function in your main load function, like shown below
```mcfunction
function #theblackswitch:<version>/loaded/set_pack_version {<args>}
```

### Arguments:
- <ins>pack_id</ins>: A unique identifier of your datapack
- <ins>major</ins>: the version major (integer)    [The most significant number]
- <ins>minor</ins>: the version minor (integer)
- <ins>patch</ins>: the version patch (integer)
- <ins>suffix</ins>: the version suffix (integer)  [The least significant number]

> [!TIP]
> This versioning uses semantic versioning: major.minor.patch.suffix

> [!TIP]
> You can set any of the version numbers to -1 to ignore them when checking

## Checking the history
To check if an older version has loaded previously on this world you can do the following.
```mcfunction
function #theblackswitch:<version>/loaded/check_if_older {<args>}
```

### Arguments:
- <ins>pack_id</ins>: A unique identifier of your datapack
- <ins>major</ins>: the version major to check against (integer)    [The most significant number]
- <ins>minor</ins>: the version minor to check against (integer)
- <ins>patch</ins>: the version patch to check against (integer)
- <ins>suffix</ins>: the version suffix to check against (integer)  [The least significant number]

### Return:
The function returns 1 when it detects an older version (non inclusive) than the version specified in the args.

> [!WARNING]
> The version check will only work when the older version of your datapack actually set it's pack version and thus added it to the world's loading history