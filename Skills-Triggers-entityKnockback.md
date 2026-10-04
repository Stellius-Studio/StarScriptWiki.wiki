## Description
Fires when an entity receives knockback. The caster and target are the entity being knocked
back. Paper uses its `EntityKnockbackEvent` and exposes the attacker for
`EntityPushedByEntityAttackEvent`. Spigot uses Bukkit's `EntityKnockbackEvent` and exposes the
source for `EntityKnockbackByEntityEvent`.

The two APIs have different cause enums: `event-cause` is the running platform's enum name,
not a normalized StarScript value. Do not assume cause strings match between platforms.
`@trigger` and `event-attacker` are only populated when that event exposes an attacking/source
entity. See [Paper and Spigot](Paper-and-Spigot#trigger-differences).


## Config
| Attribute | Description                                      | Default |
|-----------|-----------------------------------------------------|---------|
| entity    | Only fire if the knocked-back entity's type matches   | any     |


## Skill Variables
| Variable         | Description                                                      |
|------------------|----------------------------------------------------------------------|
| `event-cause`      | The platform's knockback-cause enum name; Paper and Spigot can differ. |
| `event-attacker`   | The attacker's entity type name (only set for attack-caused knockback) |


## Examples
```yaml
# @self reaches the knocked-back entity (the caster). @trigger is only set for attack-caused
# knockback and is the ATTACKER, not the knocked-back player - use event-attacker instead if
# you need to identify who did the knocking back.
Skills:
- message{m="<red>Knocked back!"} @self ~onEntityKnockback{entity=PLAYER}
```
