## Description

Fires before a cauldron's contents or level changes through buckets, bottles, washing, extinguishing or natural filling. Uses [`CauldronLevelChangeEvent`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/CauldronLevelChangeEvent.html).

Available on **Paper and Spigot**. The acting entity is the caster and trigger entity when available. Otherwise the caster is anchored at the cauldron. The cauldron location is a location target.

Empty and lava cauldrons do not have a `Levelled` value. Check `event-old-levelled` and `event-new-levelled` before reading level variables.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Current cauldron block filter; supports the usual material, tag and block-state syntax. | any |
| newBlock / result | Proposed new block materials, such as `CAULDRON`, `WATER_CAULDRON` or `LAVA_CAULDRON`; comma separated. | any |
| reason | Change reason names, such as `BUCKET_FILL`, `BUCKET_EMPTY`, `BOTTLE_FILL`, `EXTINGUISH` or `NATURAL_FILL`; comma separated. | any |
| entity | Acting entity type names. Natural changes without an entity do not match this filter. | any |
| cancel | `true` cancels the native event as soon as this trigger's filters match. | false |
| ignoreCancelled | Ignore events already cancelled before this binding runs. | false |
| sync | Run the skill body during the event when `true`; `false` runs it next tick. | true |
| delay | Delay the skill body by this many ticks. | 0 |

**Cancellation:** Prevents the proposed cauldron change and the native interaction tied to that change.

`cancel=true` applies immediately after the trigger filters match, before the skill's
conditions and any `delay=`. For a conditional veto, use `cancelevent` in a skill that
runs during the event (`sync=true`, `delay=0`). A delayed skill body cannot veto a
completed action.

## Skill Variables

Read these values as `<skill.var.event-name>`.

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Acting entity type, UUID and object, when an entity is available. |
| `event-reason` | Change reason name. |
| `event-block / event-new-block` | Current/proposed cauldron material. |
| `event-block-object / event-new-state-object` | Current block and proposed BlockState. |
| `event-block-location-object` | Independent Location snapshot at the cauldron; separate from the Block object. |
| `event-old-data / event-new-data` | Current/proposed block-data string. |
| `event-old-levelled / event-new-levelled` | Whether the current/proposed contents have a level property. |
| `event-old-level / event-new-level` | Level, only present when the corresponding levelled flag is true. |
| `event-block-world / event-block-x / event-block-y / event-block-z` | Cauldron world and coordinates. |
| `event-player / event-player-uuid` | Acting player's name and UUID, when a player is available. |

## Examples

Cancel matching attempts and play a sound at the event origin:

```yaml
Skills:
- sound{s=block.note_block.bass} @origin ~onCauldronLevelChange{reason=BUCKET_FILL,BOTTLE_FILL;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
