## Description

Fires before a block spreads from a source block to another location, including vegetation, fire and sculk spreading. The origin and default location target are the destination block. Works on **Paper and Spigot**. There is no player actor.

Cancellation prevents this proposed destination-state change. It does not remove the source block, refund a consumed item or stop future spread attempts. Formation and crop-age growth have separate triggers.

The cancellation flag is applied synchronously after trigger filters match, before skill conditions and before any `delay=`. A delayed skill body cannot later veto a completed native operation.

See the [BlockSpreadEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockSpreadEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the event block. | any |
| source / sourceBlock | Block matcher for the block that caused the spread. | any |
| newBlock / result | Comma-separated material names for the proposed destination state. | any |
| cancel | Apply the native cancellation flag when the filters match. | `false` |

Material and direction lists ignore case. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-block` | Existing event-block material. |
| `event-block-object` | Actual event block. |
| `event-block-data` | Existing block data as text. |
| `event-block-present` | Whether the event block exists; true for these native events. |
| `event-block-world` | World name. |
| `event-block-x / event-block-y / event-block-z` | Event-block coordinates. |
| `event-block-location-object` | Event-block location. |
| `event-new-block` | Proposed block material. |
| `event-new-data` | Proposed block data as text. |
| `event-new-state-object` | Proposed block-state object before application. |
| `event-source-block` | Spread source material. |
| `event-source-block-object` | Actual spread source block. |
| `event-source-block-present` | Whether the spread source block exists. |
| `event-source-block-data` | Spread source block data as text. |
| `event-source-block-world` | Spread source world name. |
| `event-source-block-x / event-source-block-y / event-source-block-z` | Spread source block coordinates. |
| `event-source-block-location-object` | Spread source location. |

## Examples

```yaml
Skills:
- message{m="<yellow>Roots attempted to spread here."} @PlayersInRadius{r=12} ~onBlockSpread{source=ROOTED_DIRT;newBlock=HANGING_ROOTS;cancel=true}
```
