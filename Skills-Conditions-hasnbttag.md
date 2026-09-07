## Description
True if the resolved item has the given NBT tag set.


## Attributes
| Attribute | Aliases | Description                                                                        | Default |
|-----------|---------|-------------------------------------------------------------------------------------------|---------|
| key       |         | The NBT tag's name                                                                          | none (required) |
| custom    |         | `true` checks StarScript's own custom NBT sub-compound instead of the item's real vanilla components | false |
| slot      |         | Which item to check: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, a numeric inventory index, `trigger` (the item a trigger fired with), or `var:NAME` (an item stashed in a skill variable) | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- message{m="This item has an owner tag."} @self ?hasnbttag{custom=true;key=owner}
```


## Aliases
None.
