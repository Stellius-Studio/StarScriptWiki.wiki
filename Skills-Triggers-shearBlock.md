## Description

Fires before a player uses shears to change a block or collect its drops, such as carving a pumpkin or harvesting honeycomb. Requires **Paper**. The player is the caster and trigger entity; the event origin and location target are the block.

Cancelling prevents this block-shearing action and its resulting drops. Breaking a block with shears uses [blockBreak](Skills-Triggers-blockBreak) instead. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

Drop counts describe the list at the moment the trigger runs; another listener can still change it.

See the [PlayerShearBlockEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/block/PlayerShearBlockEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block | [Block matcher](Skills-Scripts#block-matcher-filters) for the block being sheared. | any |
| hand | Comma-separated hands: `HAND`, `OFF_HAND`. | any |
| item | Comma-separated material names for the shearing tool. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-block` | Block material before shearing. |
| `event-hand` | Hand holding the shears. |
| `event-item` | Tool material name. |
| `event-drop-stacks` | Number of proposed drop stacks. |
| `event-drop-amount` | Sum of item amounts in the proposed drops. |

## Examples

```yaml
Skills:
- message{m="<yellow>Leave this hive intact."} @self ~onShearBlock{block=BEEHIVE,BEE_NEST;cancel=true}
```

## See Also

- [blockGrow](Skills-Triggers-blockGrow)
- [harvestBlock](Skills-Triggers-harvestBlock)
- [blockBreak](Skills-Triggers-blockBreak)
