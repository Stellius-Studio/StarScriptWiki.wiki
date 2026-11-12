## Description

Reads matching inventory items using the same item matcher as GUI recipes, including
vanilla, MythicItem/Crucible, Nexo, ItemsAdder, metadata ranges and typed PDC predicates.
Aliases: `itemquery`, `finditems`. Targets an inventory-holding entity; defaults to the caster.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| item | match, i, material, mat, m, type, t | Item matcher; `*` matches any real item. | `*` |
| inv | inventory | Comma-separated `main`, `enderchest`, or `top` inventories. | `main` |
| slots | slot | Single slot, inclusive range, comma-separated combination, `all`, or `*`. Every selected inventory must support the specified slot numbers. | `all` |
| property | data | Property to read from the first match, such as `meta.durability` or `pdc.int.stellius:quality`. | None |
| var | | Result variable prefix. | `items` |

`item`, `inv` and `slots` accept placeholders. Player `main` slots use Bukkit numbering:
hotbar `0-8`, storage `9-35`, armor `36-39`, offhand `40`. Inventory aliases are
`player`/`inventory`/`bottom`, `ender`/`ec`, and `open`/`container`, respectively.
Repeated aliases for the same inventory are counted once. GUI placeholder icons are excluded.

## Variables

With `var=items`:

| Variable | Value |
|----------|-------|
| `<skill.var.items>` | Total matching item quantity. |
| `<skill.var.items_stacks>` | Number of matching slots. |
| `<skill.var.items_slots>` | Comma-separated inventory/slot pairs, such as `main:0,main:9`. |
| `<skill.var.items_id>` | First match's provider item ID, or vanilla material ID. |
| `<skill.var.items_provider>` | First match's provider name, such as `Crucible`, `Nexo`, `ItemsAdder`, or `minecraft`. |
| `<skill.var.items_value>` | Requested property from the first match; empty when absent. |
| `var:items_item` | Item-variable snapshot of the first match, or air. |
| `items_matches` | List of inventory name, slot and item snapshots for extension/API consumers. |

This mechanic does not consume items or apply the matcher's use-time edits.

## Example

```yaml
Skills:
- queryitems{item=Crucible:RefinedIngot{pdc.int.stellius:quality=4-5};inv=main,enderchest;var=ingots;property=pdc.int.stellius:quality} @self
- |-
  message{m="High-quality ingots: <skill.var.ingots>. First quality: <skill.var.ingots_value>"} @self
```

Use [`itemsmatch`](Skills-Conditions-itemsmatch) for a boolean condition.
