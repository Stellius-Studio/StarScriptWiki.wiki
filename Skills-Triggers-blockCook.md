## Description

Fires before a block applies a cooked item result. It covers campfires, including soul campfires, and furnace-family events because FurnaceSmeltEvent extends BlockCookEvent. The result is proposed item data, not a guaranteed completed result or reward.

**Availability:** Paper and Spigot. Native source: [BlockCookEvent](https://jd.papermc.io/paper/26.3/org/bukkit/event/block/BlockCookEvent.html).

There is no player actor. The virtual caster, origin, and location target are at the cooking block.

Cancellation prevents this cooked result from being committed: the furnace does not consume its input for this completion, or the campfire does not emit and clear the cooked item. Prior fuel use and elapsed cooking time are not refunded.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

blockCook and [smelt](Skills-Triggers-smelt) share Bukkit's parent cooking handler list. A furnace operation can satisfy both tokens if you bind both. Each binding receives its own callback; cancellation is shared on the same native event. Use block=CAMPFIRE,SOUL_CAMPFIRE to restrict this trigger to campfires.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the affected block with the standard block matcher. | any |
| item / result | Material name or comma-separated names for the proposed cooked result. | any |
| source | Material name or comma-separated names for the cooking input. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Inventory` category. Enable or disable it through `Triggers.Inventory` or its case-insensitive `blockCook` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block` | The cooking block material. |
| `event-source` | Cooking input material. |
| `event-source-amount` | The item amount at callback time. |
| `event-source-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |
| `event-item` | Proposed cooked result material. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |
| `event-result` | Alias of event-item, the proposed result material. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=4} @origin ~onBlockCook{block=CAMPFIRE,SOUL_CAMPFIRE;source=BEEF;cancel=true}
```
