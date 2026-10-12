## Description

Fires before farmland gains or loses moisture. The origin and default location target are the farmland block. Works on **Paper and Spigot**. There is no player actor.

Cancellation keeps the current moisture for this attempt. It does not prevent trampling, farmland turning to dirt or future moisture attempts; those are separate actions.

The cancellation flag is applied synchronously after trigger filters match, before skill conditions and before any `delay=`. A delayed skill body cannot later veto a completed native operation.

See the [MoistureChangeEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/MoistureChangeEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the event block. | any |
| minMoisture | Minimum proposed moisture, inclusive. Requires proposed farmland data. | any |
| maxMoisture | Maximum proposed moisture, inclusive. Requires proposed farmland data. | any |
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
| `event-old-moisture-present` | Whether existing block data has a farmland moisture property. |
| `event-new-moisture-present` | Whether proposed block data has a farmland moisture property. |
| `event-old-moisture` | Existing moisture; present only for farmland data. |
| `event-new-moisture` | Proposed moisture; present only for farmland data. |
| `event-max-moisture` | Maximum supported moisture; present only for proposed farmland data. |

## Examples

```yaml
Skills:
- message{m="<yellow>Farmland attempted to dry."} @PlayersInRadius{r=12} ~onMoistureChange{block=FARMLAND;maxMoisture=6;cancel=true}
```
