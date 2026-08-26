## Description
Reads an item's lore (or one line of it) into a skill variable, as MiniMessage text. Without
`index=`, every line is joined by `\n` into one string.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|---------------------------------------------------------------------------|---------|
| var       |         | Skill-variable name to store the result in                                  | none (required) |
| index     |         | 1-based line number to read. Empty string if the lore is shorter. Omitted reads every line, joined by `\n` | none (reads all lines) |
| slot      |         | Which item to read: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, a numeric inventory index, `trigger` (the item a trigger fired with), or `var:NAME` (an item stashed in a skill variable by `generateitem` or similar) | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- getlore{var=firstline;index=1} @trigger
- message{m="<gray>Line 1: <skill.var.firstline>"} @self
```


## Aliases
None.
