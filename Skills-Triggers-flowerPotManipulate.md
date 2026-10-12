## Description

Fires when a player places a plant into an empty flower pot or takes the plant out of a filled pot, before the block and item transfer are changed.

**Availability:** Paper only. There is no Spigot fallback for this trigger. Native source: [PlayerFlowerPotManipulateEvent](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerFlowerPotManipulateEvent.html).

The player is the caster, trigger, and default entity target. The flower pot is the origin and an added location target.

Cancellation prevents this insertion or extraction and its item transfer, keeping the pot's previous contents.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the affected block with the standard block matcher. | any |
| action | PLACE to insert a plant or TAKE to remove one. | any |
| placing | true for insertion, false for extraction; can be used instead of action. | any |
| item | Material name or comma-separated names for the plant being inserted or removed. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Interaction` category. Enable or disable it through `Triggers.Interaction` or its case-insensitive `flowerPotManipulate` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block` | Pot material before the operation, such as FLOWER_POT or POTTED_POPPY. |
| `event-action` | PLACE or TAKE. |
| `event-placing` | Whether the player is inserting a plant. |
| `event-item` | Plant material being inserted or removed. For insertion, the native source may contain the player's full held-stack amount. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- message{m="<red>The display plant cannot be removed."} @self ~onFlowerPotManipulate{action=TAKE;cancel=true}
```
