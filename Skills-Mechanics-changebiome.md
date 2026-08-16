## Description
Actually changes the REAL biome data across a chunk radius — unlike
[setplayerbiome](Skills-Mechanics-setplayerbiome)'s client-only illusion, this is visible to
every player, persisted to disk, and survives a normal server restart. Pure Bukkit under the
hood — no PacketEvents dependency.

Targets a location — use `@self`/`@trigger` in the skill line's targeter to center it on a
player, or any other location targeter for anywhere else. The radius is in chunks, centered on
that location's chunk.

Fires [~onBiomeSwapped](Skills-Triggers-biomeSwapped) once applied.

Nearby online players get their affected chunks force-refreshed immediately (same unload/reload
trick as [reloadchunks](Skills-Mechanics-reloadchunks)) so the change is visible right away
instead of only after they leave and re-enter render distance.

### Permanent vs. temporary
Omit `duration=` (or `0`/negative) for a **permanent** change — it's applied once and never
rolled back automatically, not even by a crash-recovery pass. The only way to undo a permanent
change is the explicit [`/starscript rollbackbiomes`](Skills-Commands#starscript-rollbackbiomes)
admin command (see below).

Set `duration=` (ticks) for a **temporary** change — it auto-rolls-back to each affected column's
real original biome once the duration elapses. Temporary changes also roll back:
- Before a graceful server shutdown completes (never left applied across a normal restart).
- On the NEXT boot too, if the previous shutdown wasn't clean (crash/force-kill) — checked against
  the real expiry time, so a temporary change can never survive indefinitely no matter how the
  server went down.

Every applied change (permanent or temporary) keeps a per-column snapshot of what was there
before, stored in `data/biome-changes.yml` — written only while there's something to track, and
deleted once nothing's left.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| biome     |         | Vanilla biome name (e.g. `plains`, `desert`, `the_end`). Required. | none (required) |
| radius    | r       | Chunk radius around the target location's chunk, in a square. `0` = just that one chunk. | `0` |
| duration  | expiry  | Ticks until auto-rollback. `0`/negative = permanent (never auto-rolled-back). | `0` (permanent) |


## Examples
```yaml
# Permanent - no duration=, never auto-reverts.
CorruptTheForest:
  Skills:
  - changebiome{biome=warped_forest;radius=4} @location{...}
```

```yaml
# Temporary - reverts after 5 minutes (6000 ticks), or on next boot if the server crashes first.
TemporaryHeatwave:
  Skills:
  - changebiome{biome=desert;radius=2;duration=6000} @trigger
```


## Admin command
`/starscript rollbackbiomes` reverts EVERY tracked changebiome application, permanent ones
included — not just active temporary ones. Intended as a "run this before you remove StarScript"
step so no world is left permanently altered by a mechanic that no longer exists to manage it.
Reports how many changes it reverted.


## See Also
- [~onBiomeSwapped](Skills-Triggers-biomeSwapped) — fires when a changebiome application or rollback happens.
- [setplayerbiome](Skills-Mechanics-setplayerbiome) — client-only illusion version, visible to one player only, no persistence.
