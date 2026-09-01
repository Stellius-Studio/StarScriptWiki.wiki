## Description
Fires when MythicEnchants applies one or more enchantments to a player's item — through the
enchanting table, an anvil, the `/enchant` or `/mench` command, or (with `source=GENERATED`)
the first time a player equips or holds an item that was born already-enchanted (a MythicMobs
drop, a MythicCrucible-built item, `/give` with enchant NBT, vanilla loot).

Mirrors MythicEnchants' own `~onEnchantApply` trigger.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| enchant   | Only fire for this namespaced enchant id | any |
| level     | Only fire when the applied level is at least this | any |
| source    | Only fire for this apply source — `TABLE`, `ANVIL`, `COMMAND`, or `GENERATED` (item born already-enchanted) | any |


## Skill Variables
| Variable | Description |
|----------|-------------|
| `event-enchant` | The applied enchantment's namespaced id |
| `event-level`   | The level it was applied at |
| `event-source`  | `TABLE`, `ANVIL`, `COMMAND`, or `GENERATED` |


## Examples
```yaml
Skills:
- message{m="<aqua>Enchanted with <skill.var.event-enchant> <skill.var.event-level>"} @self ~onEnchantApply
```

```yaml
# Only react to enchants on items that were dropped/given already-enchanted
Skills:
- message{m="<gold>Your found gear's power awakens."} @self ~onEnchantApply{source=GENERATED}
```
