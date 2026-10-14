## Description

Checks whether the evaluated player has an inventory window open, including ordinary chests,
native station windows, and other plugins' inventories. The default crafting and creative views
do not count. `Conditions:` checks the caster; `TargetConditions:` checks target players.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| type | Exact Bukkit inventory type, case-insensitive; supports placeholders. | Any open window |
| title | Exact current title, including its legacy color codes; supports placeholders. | Any title |
| ignorecase | Ignore case for the title filter. | false |

## Examples

```yaml
Conditions:
- hasinventoryopen{type=CHEST} true
```

Use [hasstarmenuopen](Skills-Conditions-hasstarmenuopen) to check StarScript menu identity.

## Aliases

None.
