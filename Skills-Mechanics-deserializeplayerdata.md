## Description
Applies a string previously produced by [serializeplayerdata](Skills-Mechanics-serializeplayerdata)
back onto the caster's/target's inventory, ender chest, stats, potion effects, persistent data
container and/or advancement progress. Typically follows a `getstorage`/`getsql`/`getmongo`/
`getredis` read on join, restoring data captured on a (possibly different) server that shares
the same storage backend.

**Every section defaults to off**, same as `serializeplayerdata`: a section must be explicitly
requested here to be applied, even if it's present in `value=`. A requested section that's
simply absent from `value=` (e.g. it wasn't captured) is safely skipped.

**[StarSync](Addons-StarSync) is an entirely optional addon.** Native snapshots restore synchronously without it. Catalog references are detected automatically and require the corresponding StarSync catalog records. Those restores finish asynchronously; use `oncomplete` for dependent work. Missing or corrupt records stop restoration before player data is applied. See [player-data item storage](Skills-PlayerData-ItemCatalog).


## Attributes
| Attribute     | Aliases | Description                                                       | Default |
|---------------|---------|----------------------------------------------------------------------|---------|
| value         |         | The serialized string to apply (placeholders resolved, e.g. `<skill.var.playerdata>`) | none (required) |
| sections      |         | Semicolon-separated list of sections to apply, or `all` for every section | none |
| inventory     |         | `true` to restore main inventory + armor + offhand + held slot         | false |
| enderchest    |         | `true` to restore the ender chest                                      | false |
| stats         |         | `true` to restore health/food/xp/level/gamemode/respawn location/discovered recipes/fly-walk speed/locale | false |
| effects       |         | `true` to restore active potion effects (replaces the player's current effects) | false |
| pdc           |         | `true` to restore the player's whole PersistentDataContainer            | false |
| advancements  |         | `true` to restore earned advancement criteria                          | false |
| var | | Prefix for asynchronous catalog-restore status and error variables. | `playerdata_restore` |
| oncomplete | | Skill called after a successful asynchronous catalog restore. | none |
| onerror | | Skill called after an asynchronous catalog-restore failure. | none |


## Examples
```yaml
# On join, read back and apply everything that was captured
Skills:
- getstorage{key=playerdata;var=fulldata;scope=player} @trigger
- deserializeplayerdata{value=<skill.var.fulldata>;sections=all} @trigger
```


## Aliases
None.
