## Description

Fires before ordinary block formation, such as concrete powder hardening, water freezing or lava solidifying. The origin and default location target are the block that would change. Entity-caused formation, including Frost Walker, snow-golem trails and wither roses, is excluded. Block spreading is handled by [blockSpread](Skills-Triggers-blockSpread). Works on **Paper and Spigot**. There is no player actor.

Cancellation prevents this proposed formed state from being applied. It does not undo the action that caused formation, such as placing neighboring water, or stop future formation attempts.

The cancellation flag is applied synchronously after trigger filters match, before skill conditions and before any `delay=`. A delayed skill body cannot later veto a completed native operation.

See the [BlockFormEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockFormEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the event block. | any |
| newBlock / result | Comma-separated material names for the proposed formed state. | any |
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

## Examples

```yaml
Skills:
- message{m="<yellow>Concrete attempted to harden."} @PlayersInRadius{r=12} ~onBlockForm{block=WHITE_CONCRETE_POWDER;newBlock=WHITE_CONCRETE;cancel=true}
```
