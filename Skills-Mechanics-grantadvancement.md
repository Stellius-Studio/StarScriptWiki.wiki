## Description
Grants (or revokes) an **entire advancement** for a player — every remaining criterion at once,
firing the normal toast. The whole-tree companion to `awardcriteria`, which only touches one
criterion.

Targets the caster if it's a player, otherwise the skill's entity target. Drives Bukkit's own
advancement API, so MythicEnchants advancement compat is inherited automatically — this is
exactly what a vanilla completion does.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| advancement | adv, a | Namespaced advancement key, e.g. `minecraft:story/mine_stone` | none (required) |
| revoke    |         | `true` revokes every awarded criterion instead of granting | false |


## Examples
```yaml
CompleteTutorial:
  Skills:
  - grantadvancement{advancement=minecraft:story/mine_stone} @self
  - grantadvancement{advancement=minecraft:adventure/kill_a_mob} @self

WipeProgress:
  Skills:
  - grantadvancement{advancement=minecraft:end/root;revoke=true} @trigger
```


## Notes
- An unknown advancement key is a no-op (`INVALID_CONFIG`).
- To grant a single criterion instead of the whole advancement, use `awardcriteria`.


## Aliases
`advancement`, `setadvancement`
