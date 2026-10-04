# Player-Data Item Storage

**[StarSync](Addons-StarSync) is an entirely optional addon.** StarScript's native player-data saves and restores work without it. Only the optional catalog reference mode described below requires StarSync and its shared storage.

By default, `serializeplayerdata` includes the full saved item data in its result. This native mode finishes synchronously and works without StarSync.

Native item-array storage has Paper and Spigot paths using a compatible binary format. Spigot
uses the server's data fixing to read older saved items; moving newer item data to an older
Minecraft server is not guaranteed. This does not establish Spigot support for the separate
StarSync addon. See [Paper and Spigot](Paper-and-Spigot#items-conditions-and-saved-player-data).

For large Crucible inventories, StarSync's optional catalog keeps shared item data in Redis and, when enabled, MySQL. Player-data strings then hold smaller references to that catalog.

Reference strings are not standalone backups. Keep the catalog with your script storage, and make sure every server reading the strings uses the same StarSync network and database.

## Choose a Storage Mode

Keep `native` to use ordinary player-data saves without StarSync. To opt into reference mode, install standalone StarSync or its managed StarScript addon, configure shared storage, and enable `item-catalog` in StarSync's `storage.yml`.

In StarScript's `config.yml`:

```yaml
PlayerData:
  ItemStorage: native # native | reference
```

Use `reference` to make catalog storage the default, or select it for individual mechanics with `itemstorage=reference`. The mechanic setting overrides the global choice.

## Save Player Data

Reference saves finish asynchronously. Put work that needs the result in the `oncomplete` skill:

```yaml
SaveCharacter:
  Skills:
  - serializeplayerdata{inventory=true;enderchest=true;itemstorage=reference;var=character;oncomplete=StoreCharacter;onerror=SaveFailed} @self

StoreCharacter:
  Skills:
  - setstorage{key=character;value=<skill.var.character>} @self

SaveFailed:
  Skills:
  - message{m="Your character could not be saved."} @self
```

The next line in `SaveCharacter` will not wait for the save. A mechanic result of `SUCCESS` means the request was accepted, not that it finished.

| Variable | Value |
| --- | --- |
| `<skill.var.character>` | Empty while pending; the serialized result after a successful save. |
| `<skill.var.character_status>` | `pending`, `complete`, or `error`. |
| `<skill.var.character_error>` | Error text, or empty if there is no error. |

The variable names follow `var=`. For example, `var=backup` uses `backup_status` and `backup_error`.

## Restore Player Data

`deserializeplayerdata` detects catalog references automatically. It accepts `var=`, `oncomplete=`, and `onerror=`; its default status prefix is `playerdata_restore`.

All requested inventory sections must be read successfully before player data is applied. Missing or corrupt catalog records stop the restore without changing the inventory.

Only one asynchronous player-data operation can be pending per player. If the player disconnects, the old operation cannot apply to a later connection.

Inventory GUI and editing helpers cannot use unresolved references. Use native snapshots with those helpers.

## Crucible Item Updates

StarSync's `storage.yml` controls how catalog items are restored:

| Setting | Behavior |
| --- | --- |
| `item-catalog.restore: latest-local` | Use the destination's loaded Crucible definition while keeping the item's saved changes. |
| `item-catalog.restore: exact` | Restore the item exactly as saved. |
| `item-catalog.on-upgrade-failure: original` | Keep the saved original if the definition is missing or cannot be updated safely. |
| `item-catalog.on-upgrade-failure: reject` | Stop the restore if an item cannot be updated. |
| `item-catalog.include` / `exclude` | Choose which Crucible IDs can use definition-based storage and updates. |

Changed values remain exact overrides. For example, a modified numeric stat stays at its saved value; it is not treated as a bonus to add to the new default. Older items without a recorded original definition may keep old defaults because those cannot reliably be distinguished from player changes.

A missing Crucible definition can use the original-item fallback. Missing catalog records cannot. Turning off future reference saves does not remove the need for records used by existing strings.

Catalog storage only changes inventory item storage. It does not change other player-data sections or give ordinary StarScript saves StarSync's cross-server transfer protection or silent advancement behavior.

## See Also

- [serializeplayerdata](Skills-Mechanics-serializeplayerdata)
- [deserializeplayerdata](Skills-Mechanics-deserializeplayerdata)
- [StarSync addon](Addons-StarSync)
- [StarSync catalog configuration](https://github.com/Stellius-Studio/StarSync/blob/main/docs/item-catalog.md)
