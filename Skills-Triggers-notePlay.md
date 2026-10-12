## Description

Fires when a note block is about to play from player interaction or redstone. Native source: [NotePlayEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/NotePlayEvent.html).

Available on **Paper and Spigot**. The event supplies no player actor. The virtual caster, origin and location target are at the note block.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the note block with the standard block matcher. | any |
| instrument | Bukkit instrument names, comma separated, such as `PIANO` or `BASS_DRUM`. | any |
| note | Proposed numeric note IDs, comma separated, from `0` to `24`. | any |
| minNote / maxNote | Inclusive proposed note-ID bounds. | any |
| cancel | Cancel immediately when the trigger filters match. | false |
| restore | Request guarded next-tick restoration of a matched single-player tuning interaction when playback finishes cancelled. | false |

The trigger belongs to `World`. Use `Triggers.World` or its `notePlay` entry to enable or disable it. See [Triggers](Skills-Triggers) for shared options.

**Cancellation:** Prevents this note playback. On Paper, the event is checked before its note particle and sound. It does not undo tuning, player statistics, or a powered-state change that occurred before playback. A player-head custom sound can take precedence over the proposed instrument; the event can still cancel playback.

With `restore=true`, exactly one captured right-click and a matching one-step pitch increase modulo 25 can restore the prior block data and tuning statistic next tick. The block must still have the expected data, the player must remain online/alive in the same world, and the event must finish cancelled. Redstone-only playback, ambiguous multiple clicks and missing precursors are skipped. A later block change, reload or final uncancellation prevents restoration. The statistic is restored only if it is still exactly one above its captured value; other listener changes and advancements are not rolled back.

`cancel=true` acts synchronously after trigger filters, before skill conditions and before `delay=`. A delayed skill body cannot veto playback later. For a conditional veto, use `cancelevent` inline with `sync=true`, `delay=0`. Later listeners can change the final cancellation state.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block / event-block-object` | Note-block material and native block object. |
| `event-block-present` | `true`; this callback supplies the note-block location. |
| `event-block-world / event-block-x / event-block-y / event-block-z / event-block-location-object` | Coordinates and independent location snapshot. |
| `event-player-present` | `false`; this source does not identify the interacting player. |
| `event-instrument` | Proposed Bukkit instrument name. |
| `event-note` | Proposed note ID from `0` to `24`. |
| `event-tone / event-octave / event-sharped` | Proposed tone name, octave and sharp flag. |
| `event-restore-supported` | Present with `restore=true`; `true` means this native trigger stage has a restoration handler. |
| `event-restore-captured` | Present with `restore=true`; whether an attributable tuning precursor produced a guarded restoration request. It does not mean restoration has completed. |

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=2} @origin ~onNotePlay{instrument=PIANO;note=12;restore=true;cancel=true}
```

## See Also

- [Triggers](Skills-Triggers)
- [Scripts](Skills-Scripts)
