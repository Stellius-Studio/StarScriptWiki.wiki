## Description
True if the resolved item's vanilla material is one of `types=`. Uses the same `slot=` resolution
as `getnbt`/`setnbt`, so it reliably checks whatever item a trigger actually exposed (e.g.
`~onInventoryClick`'s clicked item), unlike MythicMobs' own `triggerItemType`/`itemType`
conditions which read a different data source.

For `~onInteract`, omitting `slot=` checks the material captured from the event's own hand.
It still matches after an earlier mechanic consumes the last held item. An empty offhand
does not fall back to the main hand. Use `slot=hand` or `slot=offhand` to inspect the current
contents of that equipment slot instead.


## Attributes
| Attribute | Aliases   | Description                                                              | Default |
|-----------|-----------|---------------------------------------------------------------------------|---------|
| types     | type, t, material, mat, m, i | Comma-separated list of material names                                      | none (required) |
| slot      |           | Which item to check: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, a numeric inventory index, `trigger` (the item a trigger fired with), or `var:NAME` (an item stashed in a skill variable) | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- message{m="<aqua>That's a stone axe."} @self ~onInventoryClick ?triggeritemmaterial{types=STONE_AXE}
```


## Aliases
None.
