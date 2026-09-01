## Description
True if the targeted entity currently carries a MythicEnchants enchantment-immunity flag (as set
by the [`menchenchantimmunity`](Skills-Mechanics-menchenchantimmunity) mechanic, MythicEnchants'
own `enchantimmunity` mechanic, or `MythicEnchantsAPI.grantEnchantImmunity`).

An absent or expired flag reads as `false`.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| enchant   | e       | Require the flag to cover this specific enchant id (or a `namespace:*` wildcard). Omit to accept a flag covering anything. | any |
| direction | dir, scope | Which suppression direction the flag must cover — `incoming` (enchants used against the entity) or `own` (the entity's own gear enchants) | incoming |


## Examples
```yaml
Skills:
- message{m="Your enchantments fizzle against it."} @trigger ?menchenchantimmune @NearestPlayer
```

```yaml
Skills:
- skill{s=HolyBurn} @target ?!menchenchantimmune{enchant=mythicenchants:holy_burn}
```


## Aliases
None.
