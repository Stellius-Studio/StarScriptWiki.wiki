## Description

Fires before a block grows, such as a crop advancing its age or a cactus or sugar cane growing into another block. Works on **Paper and Spigot**. The event origin and location target are the block; there is no player actor.

Set `cancel=true` to prevent this proposed growth. Cancellation keeps the existing block state. It does not stop future growth attempts. Block formation, spreading, tree growth and item consumption are separate actions.

The cancellation flag is applied immediately when the trigger filters match, including when the skill body is delayed. A delayed skill cannot later veto a completed growth attempt.

See the [BlockGrowEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockGrowEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the existing block at the growth location. | any |
| newBlock / result | Comma-separated material names for the proposed block state. | any |
| minAge | Minimum proposed age, inclusive. Only matches a proposed state with an age property. | any |
| maxAge | Maximum proposed age, inclusive. Only matches a proposed state with an age property. | any |
| cancel | Prevent the proposed growth as soon as these filters match. | `false` |

Material lists ignore case. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-block` | Existing block material at the growth location. |
| `event-new-block` | Proposed block material. |
| `event-block-object` | Actual block being changed. |
| `event-new-state-object` | Proposed block state before it is applied. |
| `event-old-data` | Existing block data as text. |
| `event-new-data` | Proposed block data as text. |
| `event-old-age-present` | Whether the existing block data has an age property. |
| `event-new-age-present` | Whether the proposed block data has an age property. |
| `event-old-age` | Existing age; present only when `event-old-age-present` is true. |
| `event-new-age` | Proposed age; present only when `event-new-age-present` is true. |
| `event-max-age` | Maximum age of the proposed block; present only when `event-new-age-present` is true. |

For growth into an adjacent location, the existing block can be `AIR`. Use `newBlock=` to match what will grow there.

## Examples

```yaml
Skills:
- message{m="<yellow>A crop attempted to mature."} @PlayersInRadius{r=12} ~onBlockGrow{newBlock=WHEAT;minAge=7;cancel=true}
```

## See Also

- [structureGrow](Skills-Triggers-structureGrow)
