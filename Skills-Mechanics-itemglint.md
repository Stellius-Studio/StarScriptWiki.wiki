## Description
Forces an item to glow (or not glow) regardless of its actual enchantments, or clears the
override so its natural enchant-based glow applies again.


## Attributes
| Attribute | Aliases | Description                                                          | Default |
|-----------|---------|---------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| state     |         | `true` forces glow, `false` forces no glow, `default`/`clear`/`null` clears the override | true    |


## Examples
```yaml
ForceGlow:
  Skills:
  - itemglint @self
```

```yaml
ForceNoGlow:
  Skills:
  - itemglint{state=false} @self
```

```yaml
ClearGlintOverride:
  Skills:
  - itemglint{state=default} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
