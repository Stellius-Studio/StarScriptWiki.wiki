## Description

Fires before a block fades, melts or disappears because of world conditions. Examples include melting ice or snow, fire burning out, coral dying and a turtle egg disappearing when it hatches. Works on **Paper and Spigot**. The event origin and location target are the block; there is no player actor.

Set `cancel=true` to prevent the proposed block change. Cancellation preserves the block for this attempt; later conditions can produce another attempt. It does not undo a separate action that happened before this fade event.

The cancellation flag is applied immediately when the trigger filters match, including when the skill body is delayed. A delayed skill cannot later veto a completed fade.

See the [BlockFadeEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockFadeEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the fading block. | any |
| newBlock / result | Comma-separated material names for the proposed replacement, such as `WATER` or `AIR`. | any |
| cancel | Prevent this fade as soon as the filters match. | `false` |

Material lists ignore case. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-block` | Existing block material. |
| `event-new-block` | Proposed replacement material. |
| `event-block-object` | Actual fading block. |
| `event-new-state-object` | Proposed block state before it is applied. |
| `event-old-data` | Existing block data as text. |
| `event-new-data` | Proposed block data as text. |

## Examples

```yaml
Skills:
- message{m="<aqua>This ice stays frozen."} @PlayersInRadius{r=12} ~onBlockFade{block=ICE;newBlock=WATER;cancel=true}
```

## See Also

- [blockGrow](Skills-Triggers-blockGrow)
- [blockBreak](Skills-Triggers-blockBreak)
