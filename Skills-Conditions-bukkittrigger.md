## Description

Checks the context of an existing trigger. Use it as an inline condition in a native MythicMobs mob's `Skills:` list or in a StarScript skill. It uses the current skill's Bukkit event and Mythic metadata when available.

| Parameters | Checks |
| --- | --- |
| `casterentity`, `triggerentity`, `castermob`, `triggermob`, `originworld`, `eventcancelled` | The [common Bukkit filters](Skills-Trigger-Filters). |
| `cause` | Bukkit damage causes such as `ENTITY_ATTACK`, `PROJECTILE`, or `FALL`, comma-separated. |
| `damager` | Entity types for the damage source. |
| `matchsource` | Which source `damager` matches. Defaults to `direct`. `resolved` checks a projectile's shooter when available. `either` checks both. |
| `projectile` | Projectile entity types, such as `ARROW`, when a projectile caused the damage. |
| `weapon` | Main-hand material of the resolved living source, comma-separated. |
| `cancelled` | Whether the underlying damage event is already cancelled. |

Damage options require a Bukkit damage event available in the current skill. Native MythicMobs damage triggers provide that event when they run for actual Bukkit damage. Stock MythicMobs still decides whether to dispatch its trigger. To observe cancelled damage on builds that support the native cancelled-damage flag, use `~onDamaged:allowcancelled` with `?bukkittrigger{cancelled=true}`.

```yaml
TrainingDummy:
  Type: ZOMBIE
  Skills:
  - message{m="The dummy took an arrow hit."} @trigger ~onDamaged ?bukkittrigger{triggerentity=PLAYER;cause=PROJECTILE;projectile=ARROW;damager=PLAYER;matchsource=resolved}
```
