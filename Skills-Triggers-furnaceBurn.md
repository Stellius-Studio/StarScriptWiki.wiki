## Description

Fires when a furnace, smoker, or blast furnace is about to start burning a new fuel item. This callback describes the proposed burn, rather than a completed cooking result.

**Availability:** Paper and Spigot. Native source: [FurnaceBurnEvent](https://jd.papermc.io/paper/26.3/org/bukkit/event/inventory/FurnaceBurnEvent.html).

There is no player actor. The virtual caster, origin, and location target are at the furnace block.

Cancellation prevents starting this new fuel burn and consuming its fuel item. It does not undo earlier fuel burns or cooking.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the affected block with the standard block matcher. | any |
| item / fuel | Material name or comma-separated material names for the fuel stack. | any |
| burning | Match the native burning flag, true or false, at callback time. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Inventory` category. Enable or disable it through `Triggers.Inventory` or its case-insensitive `furnaceBurn` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block` | FURNACE, SMOKER, or BLAST_FURNACE. |
| `event-burn-time` | Proposed burn duration in ticks. |
| `event-burning` | Whether the native event currently requests burning. |
| `event-item` | Fuel material before consumption. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=4} @origin ~onFurnaceBurn{item=LAVA_BUCKET;cancel=true}
```
