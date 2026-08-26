## Description
Overrides an item's max durability, independent of the vanilla per-material default. Read the
result back via MythicMobs' own `<item.maxDurability>` MetaKeyword (e.g.
`<caster.held.item.maxDurability>`) — there is no separate getter mechanic.


## Attributes
| Attribute        | Aliases | Description                                                              | Default |
|-------------------|---------|---------------------------------------------------------------------------|---------|
| amount             |         | The new max durability, resolved fresh per cast                             | none (required) |
| preservepercent    |         | If true, rescales the item's current damage so its remaining-durability percentage is preserved across the max change | true |
| slot               |         | Which item to modify: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, a numeric inventory index, `trigger` (the item a trigger fired with), or `var:NAME` (an item stashed in a skill variable by `generateitem` or similar) | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- setmaxdurability{amount=500} @trigger
```


## Aliases
None.
