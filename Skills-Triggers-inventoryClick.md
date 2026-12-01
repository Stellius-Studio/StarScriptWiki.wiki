## Description
Fires when a player clicks a slot in an open inventory (`InventoryClickEvent`). When the clicked
inventory is backed by a real block (an anvil, a chest, etc.), the trigger also sets a LOCATION
target and origin at that block, reachable via `@origin`.


## Config
| Attribute | Description                                                | Default |
|-----------|-----------------------------------------------------------------|---------|
| type      | Only fire if the inventory type matches                          | any     |
| click     | Only fire if the click type matches (e.g. `LEFT`, `RIGHT`, `SHIFT_LEFT`) | any     |
| slot      | Only fire if the clicked slot index matches                       | any     |
| item      | Only fire if the clicked slot's item matches this material name    | any     |


## Skill Variables
| Variable                 | Description                                                              |
|----------------------------|-----------------------------------------------------------------------------|
| `event-slot`                 | The clicked slot index                                                        |
| `event-raw-slot`             | The raw/combined slot index spanning both inventories (Bukkit's `getRawSlot()`) |
| `event-clicked-top`          | Boolean, whether the click landed in the TOP inventory of the view (e.g. an anvil's own slots) rather than the player's own inventory |
| `event-click`                | The click type name                                                            |
| `event-inventory-action`     | Bukkit's inventory action, such as `PICKUP_ALL`, `MOVE_TO_OTHER_INVENTORY`, or `NOTHING` |
| `event-inventory-block`      | Material of the clicked inventory's block when the event was captured; absent for inventories without a block location |
| `event-item`                 | The clicked slot's item material name (`AIR` if empty)                          |
| `event-item-object`          | The clicked slot's item, as a real item object (absent if the slot is empty)     |
| `event-amount`               | Stack size in the clicked slot when the event fires, or `0` for an empty slot. |
| `event-cursor-item-object`   | The item currently on the player's cursor, as a real item object (absent if the cursor is empty) |


## Examples
```yaml
Skills:
- message{m="<aqua>Clicked slot <skill.var.event-slot>"} @self ~onInventoryClick
```

`event-clicked-top` is a Java boolean, not a string, so compare it with `CompareValues` using
`type=STRING`:

```yaml
Skills:
- message{m="<aqua>Clicked the top inventory."} @self ~onInventoryClick ?CompareValues{value1=<skill.var.event-clicked-top>;value2=true;type=STRING}
```

Reaching the block behind the open inventory (e.g. changing the anvil block itself on a click):

```yaml
Skills:
- swapblock{material=CHIPPED_ANVIL;chance=0.05} @origin ~onInventoryClick{type=ANVIL;slot=2} ?compound{(CompareValues{value1=<skill.var.event-clicked-top>;value2=true;type=STRING} && !CompareValues{value1=<skill.var.event-inventory-action>;value2=NOTHING;type=STRING})}
```

## Extended inventory context

The extended context is selected automatically by `menu`, `title`, `action`, `cursor`, `rawslot`, or `slottype`. Use `inventorycontext=true` to read the additional variables without filtering. Use `inventorycontext=false` to force the original context. The original slot values and `slot=` filter are zero-based.

| Additional filter | Description |
| --- | --- |
| menu | Functional GUI script name, case-insensitive. |
| title | Exact view title, case-sensitive. |
| action | Bukkit inventory actions, such as `MOVE_TO_OTHER_INVENTORY`, comma-separated. |
| cursor | Cursor item material, or `AIR` for an empty cursor. |
| rawslot | Zero-based view slot numbers, comma-separated. |
| slottype | Bukkit slot types, such as `CONTAINER`, `QUICKBAR`, or `OUTSIDE`, comma-separated. |

Extended bindings expose `event-type`, `event-menu`, `event-title`, `event-size`, `event-clicked-title`, `event-slot-number`, `event-raw-slot-number`, `event-slot-type`, `event-shift-click`, `event-hotbar-number`, `event-material-name` and `event-cursor-material-name`. The material names are lowercase. The one-based hotbar number is zero for a click without a hotbar number. `event-hotbar-button` remains the original zero-based Bukkit value.

```yaml
Skills:
- message{m="Clicked <skill.var.event-slot-number>"} @self ~onInventoryClick{menu=Workshop;action=PICKUP_ALL;rawslot=2}
```
