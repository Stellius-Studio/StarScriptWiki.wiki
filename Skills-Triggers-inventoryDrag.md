## Description

Fires when a player drags a cursor stack across inventory slots. This is the drag request while the inventory transaction is being processed; the listed slots and cursor result describe proposed changes.

**Availability:** Paper and Spigot. Native source: [InventoryDragEvent](https://jd.papermc.io/paper/26.3/org/bukkit/event/inventory/InventoryDragEvent.html).

The player is the caster, trigger, and default entity target. A block-backed top inventory supplies the origin and a location target at its block; virtual inventories have no block variable.

Cancellation prevents all of this drag's proposed slot changes. It does not cancel unrelated clicks.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

Do not open or close inventories during the inline drag callback. Defer those UI changes by a tick. Direct writes to affected slots may be overwritten by the transaction unless the drag is cancelled first.

## Config

| Attribute | Description | Default |
|---|---|---|
| type | Top inventory type, such as CHEST or CRAFTING. | any |
| drag | Distribution mode: EVEN or SINGLE. | any |
| item | Material name or comma-separated material names for the original cursor item. | any |
| rawslot / raw-slot | Require this combined view slot to be one of the affected slots. | any |
| top | true if any affected slot is in the top inventory; false if all are outside it. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Inventory` category. Enable or disable it through `Triggers.Inventory` or its case-insensitive `inventoryDrag` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-inventory-type` | The top inventory type. |
| `event-drag` | EVEN or SINGLE. |
| `event-dragged-top` | Whether at least one top inventory slot is affected. |
| `event-slot-count` | The number of affected raw slots. |
| `event-raw-slots` | Sorted comma-separated combined view slot IDs. |
| `event-block` | Top inventory block material; absent for a virtual inventory. |
| `event-item` | The original cursor item material. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |
| `event-result-cursor` | The proposed cursor item material after the drag; AIR when empty. |
| `event-result-cursor-amount` | The item amount at callback time. |
| `event-result-cursor-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- message{m="<red>Dragging items into this chest is disabled."} @self ~onInventoryDrag{type=CHEST;top=true;cancel=true}
```

## Optional inventory title

Use `menu=` to match the Functional GUI script name or `title=` to match the exact view title. Either filter selects the extended context, which exposes `event-menu`, `event-title`, `event-type`, and `event-size`. Use `inventorycontext=true` to expose these without filtering. Use `inventorycontext=false` to force the original context. Drag slot and cursor values keep their existing indexing and snapshots.

Use the same zero-based `rawslot=` or `raw-slot=` filter with either context. The optional title is the title of the whole inventory view.

```yaml
Skills:
- message{m="Dragged across <skill.var.event-raw-slots> in <skill.var.event-title>"} @self ~onInventoryDrag{inventorycontext=true;type=CHEST;top=true}
```
