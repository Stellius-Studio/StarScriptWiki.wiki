## Description
Actually changes the REAL biome data across a radius — unlike
[setplayerbiome](Skills-Mechanics-setplayerbiome)'s client-only illusion, this is visible to
every player, persisted to disk, and survives a normal server restart. Pure Bukkit under the
hood — no PacketEvents dependency.

Targets a **location**, not an entity — use `@selfLocation` (alias `@casterLocation`) to center
it on the caster, or `@location{...}`/`@origin`/`@target` for anywhere else. **Don't use `@self`
or `@trigger`** — those are entity targeters, and MythicMobs' entity-to-location fallback for a
location-only mechanic like this one doesn't reliably reach it for a real player caster; the
skill line dispatches without error but nothing happens. Always target a real location targeter
directly.

The radius is in **blocks**, measured from the target location's exact position (not rounded to
a chunk boundary) — `radius=20` covers a real 20-block square around that point, internally
painted in whichever chunks it touches.

Fires [~onBiomeSwapped](Skills-Triggers-biomeSwapped) once applied.

Nearby online players get their affected chunks force-refreshed immediately (via Paper's
`World.refreshChunk`) so the change is visible right away instead of only after they leave and
re-enter render distance.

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
| radius    | r       | Block radius around the target location, in a square. `0` = just that column. | `0` |
| duration  | expiry  | Ticks until auto-rollback. `0`/negative = permanent (never auto-rolled-back). | `0` (permanent) |


## Examples
```yaml
# Permanent - no duration=, never auto-reverts.
CorruptTheForest:
  Skills:
  - changebiome{biome=warped_forest;radius=64} @location{...}
```

```yaml
# Temporary - reverts after 5 minutes (6000 ticks), or on next boot if the server crashes first.
# @selfLocation centers it on whichever player/entity triggered the script.
TemporaryHeatwave:
  Skills:
  - changebiome{biome=desert;radius=32;duration=6000} @selfLocation
```


## Admin command
`/starscript rollbackbiomes` reverts EVERY tracked changebiome application, permanent ones
included — not just active temporary ones. Intended as a "run this before you remove StarScript"
step so no world is left permanently altered by a mechanic that no longer exists to manage it.
Reports how many changes it reverted.


## See Also
- [~onBiomeSwapped](Skills-Triggers-biomeSwapped) — fires when a changebiome application or rollback happens.
- [setplayerbiome](Skills-Mechanics-setplayerbiome) — client-only illusion version, visible to one player only, no persistence.
