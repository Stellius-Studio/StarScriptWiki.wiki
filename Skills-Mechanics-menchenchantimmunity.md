## Description
Grants (or clears) a temporary MythicEnchants **enchantment-immunity flag** on the caster or
targeted entity — primarily for making a boss/elite briefly unaffected by enchant effects
(Sharpness/Smite bonus damage, an attacker's on-hit debuff enchants, its own gear enchants).

While an entity carries the flag, MythicEnchants' trigger dispatcher skips every covered enchant
against it — no skill line, no `?condition`, no `<math:>` evaluation runs. Native `EnchantData:`
datapack effect components run inside Minecraft's own enchantment engine and are **not** affected;
everything driven by `Skills:` lines (custom enchants, `EnchantData`+`Skills` hybrids, and
`vanilla_enchants.yml` overrides) is covered. The flag lives on the entity's PDC and is pruned
lazily on expiry.

Pairs with the [`menchenchantimmune`](Skills-Conditions-menchenchantimmune) condition.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| mode      | m       | `grant` (add/refresh the flag) or `clear` (remove it) | grant |
| duration  | dur, d  | How long the flag lasts — `<n>t` (ticks), `<n>s` (seconds), or `-1`/`never`/`forever` (until cleared). `grant` only. | 200t |
| scope     | sc      | Which direction to suppress — `incoming` (enchants used against the entity), `own` (the entity's own gear enchants), or `all` | incoming |
| enchants  | enchant, e | Comma/space list of what to make immune to — `*`/`all` (every enchant), `namespace:*` wildcards (e.g. `minecraft:*`), and/or exact ids | * (all) |


## Examples
```yaml
# Boss shrugs off all incoming enchant effects for 8s below 30% HP
FrenziedGolem:
  Type: IRON_GOLEM
  Skills:
  - menchenchantimmunity{duration=8s} @self ~onTimer:100 ?health{h=<0.3}
```

```yaml
# Immune to two specific custom enchants, both directions, for its whole life
- menchenchantimmunity{enchants=mythicenchants:holy_burn,mythicenchants:frostbite;scope=all;duration=-1} @self ~onSpawn
- menchenchantimmunity{mode=clear} @self ~onDeath
```

```yaml
# On an attack, briefly make the victim immune to all vanilla enchants
- menchenchantimmunity{enchants=minecraft:*;duration=3s} @target ~onAttack
```


## Aliases
None.
