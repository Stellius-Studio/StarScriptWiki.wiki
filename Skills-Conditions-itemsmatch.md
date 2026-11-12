## Description

Checks the quantity of inventory items matching a GUI recipe item rule.
Alias: `hasmatchingitems`. Evaluates an inventory-holding entity on the server thread.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| item | match, i, material, mat, m, type, t | Vanilla, MythicItem/Crucible, Nexo or ItemsAdder matcher, optionally with metadata/PDC rules. | `*` |
| inv | inventory | Inventory names, as supported by `queryitems`. | `main` |
| slots | slot | Slot selection, as supported by `queryitems`. | `all` |
| amount | a | Quantity comparison: `>`, `>=`, `<`, `<=`, `=`, or `!=` followed by an integer. | `>0` |

These attributes are literal configuration values. The inventory contents are read each
time the condition is checked. No item edits or consumption occur.

## Example

```yaml
Conditions:
- itemsmatch{item=Crucible:RefinedIngot{pdc.int.stellius:quality=4-5};amount=>=2} true
```

See [queryitems](Skills-Mechanics-queryitems) for inventory names, slot numbering and snapshots.
