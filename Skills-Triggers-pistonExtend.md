## Description

Fires before a piston extends and moves its affected blocks. The origin is the piston; the piston and affected block locations are targets. Works on **Paper and Spigot**. There is no player actor.

Cancellation prevents this proposed extension and its affected block movements. It does not remove the power source or stop later extension attempts.

The cancellation flag is applied synchronously after trigger filters match, before skill conditions and before any `delay=`. A delayed skill body cannot later veto a completed native operation.

See the [BlockPistonExtendEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockPistonExtendEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the event block. | any |
| face / direction | Comma-separated native movement directions. | any |
| sticky | Require a sticky or ordinary piston. | any |
| affected / moved | Comma-separated materials; matches when any affected block has a listed material. An empty block list does not match this filter. | any |
| minBlocks | Minimum native affected-block count, inclusive. | any |
| maxBlocks | Maximum native affected-block count, inclusive. | any |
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
| `event-face` | Native affected-block movement direction. |
| `event-sticky` | Whether the event identifies a sticky piston. |
| `event-block-count` | Number of blocks in the native affected list. |
| `event-affected-blocks` | Independent immutable list of actual affected Block objects. Paper may include blocks that would break as well as blocks that would move. |
| `event-affected-materials` | Distinct current affected materials as comma-separated text. |

## Examples

```yaml
Skills:
- message{m="<yellow>A piston attempted to move stone."} @PlayersInRadius{r=12} ~onPistonExtend{affected=STONE;minBlocks=1;cancel=true}
```
