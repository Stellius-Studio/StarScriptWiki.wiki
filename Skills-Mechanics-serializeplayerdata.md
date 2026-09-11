## Description
Captures the caster's/target's inventory, ender chest, stats, potion effects, persistent data
container and/or advancement progress into a single portable string, written to a skill
variable (`<skill.var.NAME>`).

Meant to be chained straight into [setstorage](Skills-Mechanics-setstorage)/[setsql](Skills-Mechanics-setsql)/[setmongo](Skills-Mechanics-setmongo)/[setredis](Skills-Mechanics-setredis)'s
`value=` so the result survives a player switching servers: capture on quit/logout, then
[deserializeplayerdata](Skills-Mechanics-deserializeplayerdata) on the next server's join after
reading the same shared storage backend back with `getstorage`/`getsql`/etc.

Item stacks are encoded via real vanilla NBT (every component/enchant/custom-NBT tag survives),
not Java serialization.

**Every section defaults to off**: nothing is captured unless explicitly requested, either via
`sections=` or a standalone `key=true` flag (the two are combinable; the result is their union).


## Attributes
| Attribute     | Aliases | Description                                                                  | Default |
|---------------|---------|--------------------------------------------------------------------------------------|---------|
| sections      |         | Semicolon-separated list of sections to capture, or `all` for every section (see below) | none |
| inventory     |         | `true` to capture main inventory + armor + offhand + held slot                          | false |
| enderchest    |         | `true` to capture the ender chest                                                       | false |
| stats         |         | `true` to capture health/food/xp/level/gamemode/respawn location/discovered recipes/fly-walk speed/locale | false |
| effects       |         | `true` to capture active potion effects                                                 | false |
| pdc           |         | `true` to capture the player's whole PersistentDataContainer (any plugin's stashed data) | false |
| advancements  |         | `true` to capture earned advancement criteria                                           | false |
| var           |         | The skill-variable name to write the result into                                        | playerdata |

`sections=` and the per-section flags can be combined freely, e.g. `sections=inventory;pdc` is
the same as `inventory=true;pdc=true`, and either can be layered with an extra flag.


## Examples
```yaml
# Capture everything on quit, save it to storage keyed by the player
Skills:
- serializeplayerdata{sections=all;var=fulldata} @trigger
- setstorage{key=playerdata;value=<skill.var.fulldata>;scope=player} @trigger

# Capture only inventory + advancements
Skills:
- serializeplayerdata{inventory=true;advancements=true;var=partial} @trigger
```


## Aliases
None.

The output is a native string variable, so `<skill.var.playerdata>` can be passed directly
to storage or `deserializeplayerdata` without an abstract-object wrapper. The optional
[offline inventory service](Skills-OfflineInventories) reuses this same snapshot format.
