## Description

Fires before water or lava flows from a source block to a destination, or before a dragon egg moves to another block. The origin is the source; source and destination locations are targets. Works on **Paper and Spigot**. There is no player actor.

Cancellation prevents this specific movement into its destination. It does not remove the source liquid or stop unrelated flow attempts. A fluid changing its own level is a separate operation.

The cancellation flag is applied synchronously after trigger filters match, before skill conditions and before any `delay=`. A delayed skill body cannot later veto a completed native operation.

See the [BlockFromToEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockFromToEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the event block. | any |
| to / toBlock | Block matcher for the current destination block. | any |
| face / direction | Comma-separated BlockFace names for the movement direction. | any |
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
| `event-face` | Native movement direction; dragon-egg movement can use SELF. |
| `event-to-block` | Destination material. |
| `event-to-block-object` | Actual destination block. |
| `event-to-block-present` | Whether the destination block exists. |
| `event-to-block-data` | Destination block data as text. |
| `event-to-block-world` | Destination world name. |
| `event-to-block-x / event-to-block-y / event-to-block-z` | Destination block coordinates. |
| `event-to-block-location-object` | Destination location. |

## Examples

```yaml
Skills:
- message{m="<yellow>Water attempted to flow east."} @PlayersInRadius{r=12} ~onBlockFromTo{block=WATER;face=EAST;cancel=true}
```
