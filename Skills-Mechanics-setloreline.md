## Description
Replaces an item's entire lore, or one specific line of it, with MiniMessage text. Named
`setloreline` (not `setlore`) to avoid colliding with MythicCrucible's own `setLore` mechanic.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|---------------------------------------------------------------------------|---------|
| line      |         | The lore line's text, in MiniMessage format                                 | none (required) |
| index     |         | 1-based line number to replace. Omitted replaces the WHOLE lore with just this one line. Extends the lore with blank lines if the index is past the current end | none (replaces whole lore) |
| slot      |         | Which item to modify: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, a numeric inventory index, `trigger` (the item a trigger fired with), or `var:NAME` (an item stashed in a skill variable by `generateitem` or similar) | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- setloreline{line="<gray>A mysterious blade."} @trigger

- setloreline{line="<red>Cursed";index=2} @trigger
```


## Aliases
None.
