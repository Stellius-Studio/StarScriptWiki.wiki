## Description

Fires when a player selects a server-backed recipe in a stonecutter menu, before the server prepares its output. The output item is a recipe preview; selecting it does not consume ingredients or complete a craft.

**Availability:** Paper only. There is no Spigot fallback for this trigger. Native source: [PlayerStonecutterRecipeSelectEvent](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerStonecutterRecipeSelectEvent.html).

The player is the caster, trigger, and default entity target. A block-backed inventory sets the origin and adds a location target at the stonecutter; a virtual inventory has no block variable.

Cancellation prevents the result-preparation branch for this selection. Paper may have already updated the internal requested recipe index when the event fires; cancellation does not promise restoration of the previous index. It does not prevent all later result-slot clicks.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

Paper does not emit this event for a selected entry that has no actual server recipe. To control taking output items, also use the existing [inventoryClick](Skills-Triggers-inventoryClick) trigger with type=STONECUTTER and the result slot.

## Config

| Attribute | Description | Default |
|---|---|---|
| recipe | Full namespaced selected recipe key. | any |
| source | Material name or comma-separated names for the current input. | any |
| item / result | Material name or comma-separated names for the recipe preview output. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Inventory` category. Enable or disable it through `Triggers.Inventory` or its case-insensitive `stonecutterSelect` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-inventory-type` | STONECUTTER. |
| `event-block` | STONECUTTER for a block-backed menu; absent for a virtual inventory. |
| `event-recipe` | Selected recipe's full namespaced key. |
| `event-source` | Current input material. |
| `event-source-amount` | The item amount at callback time. |
| `event-source-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |
| `event-item` | Proposed recipe result material. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |
| `event-result` | Alias of event-item. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- message{m="<red>That stonecutting recipe is locked."} @self ~onStonecutterSelect{item=STONE_BRICKS;cancel=true}
```
