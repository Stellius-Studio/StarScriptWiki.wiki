## Description
Appends one MiniMessage line to the end of an item's existing lore, creating the lore if the item
has none.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|---------------------------------------------------------------------------|---------|
| line      |         | The lore line's text, in MiniMessage format                                 | none (required) |
| slot      |         | Which item to modify: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, a numeric inventory index, `trigger` (the item a trigger fired with), or `var:NAME` (an item stashed in a skill variable by `generateitem` or similar) | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- addloreline{line="<gray>+1 Sharpness"} @trigger
```


## Aliases
None.
