## Description

Fires before a TNT block becomes a primed TNT entity, including direct ignition, redstone, fire, projectiles and explosions. Uses the current Bukkit TNTPrimeEvent. Native source: [`TNTPrimeEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/TNTPrimeEvent.html).

Available on **Paper and Spigot**. The priming entity is the caster and trigger entity when supplied by the native event. Otherwise the caster is anchored at the TNT block. The TNT block is a location target.

A native cause can be known while its priming block is absent, including some redstone paths. Dispensers firing TNT directly do not produce this TNT-block event.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | TNT block filter with the usual material, tag and block-state syntax. | any |
| cause | `FIRE`, `REDSTONE`, `PLAYER`, `EXPLOSION`, `PROJECTILE`, `BLOCK_BREAK` or `DISPENSER`; comma separated. | any |
| entity | Priming entity type names. Attempts without an entity do not match. | any |
| primingBlock / sourceBlock | Priming block filter. Attempts without a supplied source block do not match. | any |
| cancel | Cancel the native event immediately after these trigger filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents this TNT priming attempt. With cause `BLOCK_BREAK`, the TNT block is still broken; cancellation only prevents the primed entity. It does not cancel a separate explosion or affect already primed TNT entities.

`cancel=true` applies immediately after the trigger filters match, before skill
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill
that runs during the event (`sync=true`, `delay=0`). A delayed skill cannot veto
a completed action.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block / event-block-object` | TNT material and block object. |
| `event-block-world / event-block-x / event-block-y / event-block-z` | TNT block world and coordinates. |
| `event-cause` | Priming cause name. |
| `event-entity / event-entity-uuid / event-entity-object` | Priming entity type, UUID and object, when supplied. |
| `event-player / event-player-uuid` | Priming player's name and UUID, when applicable. |
| `event-priming-block-present` | Whether the native event supplies a priming block. |
| `event-priming-block / event-priming-block-object` | Priming block material and object, when supplied. |
| `event-priming-block-world / event-priming-block-x / event-priming-block-y / event-priming-block-z` | Priming block world and coordinates, when supplied. |

## Examples

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onTntPrime{cause=REDSTONE,PLAYER;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)

