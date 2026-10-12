## Description

Fires before fire consumes a block. The origin and default location target are the block that would burn. Works on **Paper and Spigot**. There is no player actor.

Cancellation prevents this fire attempt from replacing or removing the burned block. It does not extinguish nearby fire or stop later burn attempts.

The cancellation flag is applied synchronously after trigger filters match, before skill conditions and before any `delay=`. A delayed skill body cannot later veto a completed native operation.

See the [BlockBurnEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockBurnEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the event block. | any |
| source / sourceBlock | Block matcher for the igniting source block. An explicit filter does not match when the source is absent. | any |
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
| `event-source-block` | Igniting source material; present only when the block exists. |
| `event-source-block-object` | Actual igniting source block; present only when the block exists. |
| `event-source-block-present` | Whether the igniting source block exists. |
| `event-source-block-data` | Igniting source block data as text. |
| `event-source-block-world` | Igniting source world name. |
| `event-source-block-x / event-source-block-y / event-source-block-z` | Igniting source block coordinates. |
| `event-source-block-location-object` | Igniting source location. |

## Examples

```yaml
Skills:
- message{m="<yellow>Fire attempted to burn these planks."} @PlayersInRadius{r=12} ~onBlockBurn{block=OAK_PLANKS;cancel=true}
```
