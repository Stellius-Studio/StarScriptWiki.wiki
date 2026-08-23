## Description
Sets the modern (1.21.4+) list-based custom model data component, distinct from the legacy
single-integer value the `hascustommodeldata` condition checks.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| floats    |         | CSV of float values                                                              | none    |
| flags     |         | CSV of booleans                                                                   | none    |
| strings   |         | CSV of strings                                                                    | none    |
| colors    |         | CSV of hex colors (`RRGGBB`)                                                      | none    |


## Examples
```yaml
TagCustomVariant:
  Skills:
  - custommodeldatacomponent{floats="1.0,2.5";flags="true,false";strings="rare,glowing";colors="FF0000,00FF00"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
