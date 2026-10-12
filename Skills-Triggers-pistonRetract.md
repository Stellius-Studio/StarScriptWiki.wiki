## Description

Fires for a piston-retraction attempt and its proposed carried-block movement. The origin is the piston; the piston and affected block locations are targets. Works on **Paper and Spigot**. There is no player actor.

Cancellation vetoes the proposed carried-block movement, such as a sticky piston pulling a block. The piston base or head can already have started retracting when this event fires; cancellation alone does not roll back those earlier steps or guarantee that the piston stays extended. An empty affected list has no carried-block movement to veto.

Set `restore=true` to attempt a guarded repair of the earlier extended sticky-piston base and head on supported pull paths. The repair runs on the next tick only if the source event is still cancelled after other listeners and the relevant block states remain unchanged. It is skipped when another action changed those blocks or the runtime cannot safely restore them. This does not prevent later genuine piston attempts.

The cancellation flag is applied synchronously after trigger filters match, before skill conditions and before any `delay=`. A delayed skill body cannot later veto a completed native operation.

See the [BlockPistonRetractEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockPistonRetractEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the event block. | any |
| face / direction | Comma-separated native movement directions. Use event-face rather than assuming the piston-facing direction. | any |
| sticky | Require a sticky or ordinary piston. | any |
| affected / moved | Comma-separated materials; matches when any affected block has a listed material. An empty block list does not match this filter. | any |
| minBlocks | Minimum native affected-block count, inclusive. | any |
| maxBlocks | Maximum native affected-block count, inclusive. | any |
| restore | Attempt to restore the earlier extended sticky base/head after final cancellation on supported paths. Requires cancellation; unchanged-state checks can skip the repair. | `false` |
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
| `event-block-count` | Number of blocks in the native affected list; can be zero. |
| `event-affected-blocks` | Independent immutable list of actual blocks involved in the proposed movement. |
| `event-affected-materials` | Distinct current affected materials as comma-separated text. |
| `event-restore-supported` | Provided with restore=true: whether this event has a restoration handler. |
| `event-restore-captured` | Provided with restore=true: whether the earlier native state was captured. The final cancellation and unchanged-state guards can still skip the repair. |

## Examples

```yaml
Skills:
- message{m="<yellow>A sticky piston attempted to pull stone."} @PlayersInRadius{r=12} ~onPistonRetract{sticky=true;affected=STONE;minBlocks=1;cancel=true;restore=true}
```
