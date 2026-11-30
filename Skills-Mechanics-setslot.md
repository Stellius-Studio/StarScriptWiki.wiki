## Description
Applies [item-data actions](Skills-Mechanics-itemdata) to existing stacks in selected inventory
slots. This can change item durability/PDC or swap the model of a GUI icon while the menu is
open. Stack quantities are preserved; empty slots are skipped.

## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| `slot` | `slots`, `s` | Zero-based slot, inclusive range, or comma-separated combination, such as `17`, `18-26`, or `0,9,18-26`. Supports placeholders. | Required. |
| `inv` | `inventory`, `i` | `main` (player inventory), `enderchest`, or `top` (currently open top inventory). Aliases match `dropslot`: `player`/`inventory`/`bottom`, `ender`/`ec`, and `open`/`container`. Supports placeholders. | `main` |
| `meta` | | Metadata action blocks such as `durability{SUB=1}` or `item_model{SET="my_pack:furnace_burn_full"}`. | No edits. |
| `pdc` | | Typed PDC action blocks. | No edits. |

The entity target owns the inventory; without a targeter, the caster is used. `inv=top` is
explicit: omitting it edits the main inventory even while a GUI is open. Main-inventory slots
use Bukkit player-inventory indices; top-inventory slots count left to right from zero.

Overlapping selections edit each slot once. Ranges are bounded to the inventory size. Invalid
selection syntax is rejected. Edits are validated for every selected nonempty stack before
any are written; an invalid action on one stack cancels the batch for that target.

## Examples
```yaml
WearInventoryTool:
  Skills:
  - setslot{slot=17;meta=durability{SUB=1}} @self

UpdateWorkshopSprite:
  Skills:
  - setslot{slot=18;inv=top;meta=item_model{SET="my_pack:furnace_burn_full"}} @self

UpdateWorkshopRow:
  Skills:
  - setslot{slots=18-26;inv=top;meta=item_model{SET="my_pack:furnace_burn_full"}} @self
```

Use your resource pack's actual item model key. Unqualified keys such as `furnace_burn_full`
resolve under `minecraft:`. Setting the key does not generate a model asset or install a pack.
`item_model`, `itemmodel`, and `item-model` are equivalent; `REM`/`RESET` clears the override.

These lines can also run inside a menu icon's `Skills` or `Click` handlers. For a plain
decorative icon, the change remains for the current open menu. Reopening rebuilds the menu
from its configured icons. Animated frames, recipe previews, and progress indicators may
overwrite manual edits on their next redraw.

Editing a real StarScript functional input refreshes that region's recipe state. Shared
station changes are copied to its other open viewers. Ghost placeholders remain marked as
GUI-owned items, so changing their appearance does not make them collectible player items.

## Aliases
`setslots`

## See Also
- [Item Data](Skills-Mechanics-itemdata)
- [Drop Slot](Skills-Mechanics-dropslot)
- [Menus](Skills-Menus)

## Functional GUI stat slots

[StatBonus](Skills-Menus-StatBonus) slot previews are protected. Use the menu's transfer controls or the StatBonus Java API to update the stored item.
