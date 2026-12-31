# ROG Resource Pack

The custom item resource pack for the ROG server, Minecraft Java Edition.

- **Version:** 26.3.1 (for Minecraft 26.3; 26.2 still loads it)
- **Item numbers:** see [List of items.txt](List%20of%20items.txt)

## Folders

| Folder | Contents |
|---|---|
| `assets/minecraft/items` | Connects each custom model data number to its model |
| `assets/rog` | ROG items, models, equipment and textures |
| `assets/hh` | Hungry Hermits items, models and textures (numbers 700-750) |

## Version numbers

Release tags are the newest Minecraft version the pack supports, then the pack's revision number for that version. For example, `26.3.1` is the first revision for Minecraft 26.3, and the next one is `26.3.2`.

## Building the zip

Zip the `assets` folder, `pack.mcmeta` and `pack.png` together, so that `pack.mcmeta` is at the top level of the zip and not inside another folder.

If the server sends the pack to players, update `resource-pack-sha1` in `server.properties` each time the zip changes.
