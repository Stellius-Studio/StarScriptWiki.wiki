## Description
Sets which blocks an item is allowed to place on or break while its holder is in Adventure mode.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect, see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| mode      |         | `place` or `break`; which Adventure-mode predicate to set                       | break   |
| blocks    | block, b, types, type, t, materials, material, mat, m | CSV of block material names this item is allowed to affect                       | none (required) |


## Examples
```yaml
RestrictAdventureBreaking:
  Skills:
  - adventurepredicate{mode=break;blocks="STONE,COBBLESTONE,DEEPSLATE"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem): the full `slot=` reference, and how to target the item that triggered a script.
