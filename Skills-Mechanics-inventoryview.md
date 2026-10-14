## Description

Reads the evaluated player's current inventory view into a skill variable. This also queries the
default crafting/creative view when the player has no other window open. Runs on Paper and Spigot.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| field | `title`, `type`, `size`, `viewers`, or `menu`. | type |
| var | Skill variable receiving the string result. | inventoryview |

`size` counts top-inventory slots, excluding the player's lower inventory. `viewers` counts
viewers of that top inventory. `title` includes legacy color codes. `menu` returns a StarScript
script name, or an empty string for other inventories. Unknown fields fail without writing a result.

## Examples

```yaml
Skills:
- inventoryview{field=title;var=window-title} @self
- |-
  message{m="Current window: <skill.var.window-title>"} @self
```

## Aliases

None.
