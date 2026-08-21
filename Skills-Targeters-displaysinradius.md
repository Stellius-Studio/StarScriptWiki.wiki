## Description
Targets text/item/block displays and interaction entities within `radius=` of the caster.
`types=` filters which of those four kinds count.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| radius | r | Search radius around the caster | 8 |
| types | | CSV of `TEXT`, `ITEM`, `BLOCK`, `INTERACTION` | `TEXT,ITEM,BLOCK,INTERACTION` |


## Examples
```yaml
ClearNearbyDisplays:
  Skills:
  - remove @displaysinradius{radius=12}
```

```yaml
# Only interaction entities.
FindInteractionHitboxes:
  Skills:
  - message{m="Found an interaction entity"} @DIR{radius=6;types=INTERACTION}
```


## Aliases
`@DIR`


## See Also
- [Targeters](Skills-Targeters) — how built-in and custom targeters work together.
