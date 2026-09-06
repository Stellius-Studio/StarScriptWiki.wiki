## Description
Edits metadata and persistent data on the item selected by `slot`. The `meta` and `pdc`
attributes contain dot-separated `TARGET{ACTION=INPUT}` blocks, executed in written order.
Edits are prepared on a copy; invalid operations do not replace the original item.

## Attributes
| Attribute | Description | Default |
|-----------|-------------|---------|
| `slot` | Selected equipment/inventory/trigger/variable item, using the item-component slot resolver. | Context-sensitive, otherwise hand. |
| `meta` | Metadata action blocks, such as `durability{ADD=-5}.maxdurability{SUB=1}`. | No edits. |
| `pdc` | Typed PDC action blocks, such as `int.myserver:charges{SET=17}`. | No edits. |

These attributes also work on the shared item-component mechanics (including durability,
lore, and component setters), `itemglint`, `itemcolor`, `itemtooltip`, `generateitem`, and
`dropslot`, and [`setslot`](Skills-Mechanics-setslot). They run after the mechanic's normal item mutation; generation edits the new item,
and dropslot edits each dropped stack before spawning it. They are StarScript attributes,
not extensions to third-party MythicMobs mechanics such as `giveitem`.

## Actions
Action names are case-insensitive. Targets retain their field/key spelling.

| Action | Aliases | Meaning |
|--------|---------|---------|
| `ADD` | `+` | Add the signed numeric input. |
| `SUB` | `-` | Subtract the signed numeric input. |
| `MULT` | `x`, `*` | Multiply by the numeric input. |
| `DIV` | `/` | Divide by the numeric input. Zero is invalid. Integer fields require an integral result. |
| `ABS` | | Absolute value of the current numeric field. Input is ignored; use `true`. |
| `REM` | `DEL`, `DELETE`, `REMOVE` | Delete the field where supported. Input is ignored; use `true`. |
| `SET` | | Assign the supplied absolute value. |
| `RESET` | | Restore the Bukkit material default, or remove an absent-by-default field. Input is ignored; use `true`. |
| `USE` | | Compatibility form: signed numbers adjust; unsigned numbers assign. |

`RESET` on remaining durability fills it to the current maximum; raw damage resets to zero.
PDC keys have no Bukkit defaults, so resetting one deletes it. Custom provider definition
defaults are not reloaded. Removal restrictions and supported metadata fields are described
under [Item Rules](Skills-Menus-ItemRules).

## Input types
Metadata uses the field's expected type. Supply plain numbers (`256`), booleans, or quoted
strings (`"Display Name"`). Explicit scalar prefixes include `int/17`, `long/256`, `float/1.5`,
`double/2.5`, `short/12`, `byte/1`, `boolean/true`, and `string/"Display Name"`.

PDC types can be declared in the target (`int.myserver:charges{SET=17}`), or supplied before
the input (`myserver:charges{SET=int/17}`). Use typed targets for `REM`, `RESET`, and `ABS`.
Existing PDC array syntax remains available through typed targets and YAML list inputs.
Numeric operations require an existing numeric value. Field bounds and integer overflow
checks still apply. Attributes are configuration literals; action inputs are not placeholders.

## Examples
```yaml
WorkshopItemEdits:
  Skills:
  - 'itemdata{slot=hand;meta=durability{ADD=-5}.maxdurability{SUB=1};pdc=myserver:charges{SET=int/17}} @self'
  - 'itemdata{slot=hand;meta=display-name{SET="Display Name"}} @self'
  - 'itemdata{slot=hand;pdc=int.myserver:charges{MULT=2}} @self'
  - 'itemdata{slot=hand;pdc=int.myserver:charges{DEL=true}} @self'
```

Mechanic edits affect the whole selected stack while preserving its quantity. GUI ingredient
edits still require an unstacked ingredient. Lowering Bukkit maximum durability retains raw
damage, which can further reduce remaining durability.

## Aliases
`edititemdata`

## See Also
- [Set Slot](Skills-Mechanics-setslot): bulk inventory and live GUI icon edits.
- [Item Rules](Skills-Menus-ItemRules)
- [Triggered Item](Skills-Targeters-triggereditem)
