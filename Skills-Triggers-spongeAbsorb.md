## Description

Fires before a sponge applies its proposed water-absorption changes. The origin is the sponge; the sponge and affected block locations are targets. Works on **Paper and Spigot**. There is no player actor.

Cancellation prevents this absorption batch from removing water and prevents the dry sponge becoming wet for that attempt. It does not undo sponge placement, refund its item or stop later absorption attempts.

The cancellation flag is applied synchronously after trigger filters match, before skill conditions and before any `delay=`. A delayed skill body cannot later veto a completed native operation.

See the [SpongeAbsorbEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/SpongeAbsorbEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the event block. | any |
| affected / absorbed | Comma-separated current world materials; selects the whole batch when any affected location matches. | any |
| minBlocks | Minimum proposed absorption block count, inclusive. | any |
| maxBlocks | Maximum proposed absorption block count, inclusive. | any |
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
| `event-block-count` | Number of proposed absorption states. |
| `event-affected-states` | Independent immutable list of the native proposed BlockState objects. These describe the planned state after absorption, often AIR. |
| `event-affected-materials` | Distinct existing world materials at affected locations before the batch is applied. |

## Examples

```yaml
Skills:
- message{m="<yellow>A sponge attempted to absorb water."} @PlayersInRadius{r=12} ~onSpongeAbsorb{affected=WATER;minBlocks=1;cancel=true}
```
