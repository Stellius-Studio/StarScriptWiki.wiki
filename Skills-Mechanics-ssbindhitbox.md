# ssbindhitbox

Summons one real mob and binds it to one or more Model Engine sub-hitboxes on the targeted entity. Use `onSummon` to pass variables to the newly bound mob. This StarScript mechanic works in both editions with Model Engine 4 and MythicMobs. Model Engine's own `bindhitbox` remains available.

## Pass a variable to a bound mob

Run `BindPlanet` from the mob wearing the `orrery` model after its `b_core` sub-hitbox is initialized. Define `PlanetHit` as a Mythic mob so it has a variable registry.

```yaml
BindPlanet:
  Skills:
    - setvariable{var=skill.planet;type=STRING;value=mars}
    - ssbindhitbox{m=orrery;p=b_core;type=PlanetHit;onSummon=InitPlanet} @self

InitPlanet:
  Skills:
    - setvariable{var=target.planet;type=STRING;value=<skill.var.planet>}
```

Leave the callback line's targeter off to inherit the newly bound mob. The original caster, trigger and skill variables remain available. An explicit `@self` inside the callback selects the original caster. On a Mythic mob, the parent, owner and optional faction are set before the callback runs. The callback runs after spawn, so it cannot supply values to an earlier spawn trigger.

## Attributes

| Attribute | Aliases | Default | Meaning |
| --- | --- | --- | --- |
| model | m, mid, modelid | required | Model ID on the targeted entity. |
| part | p, pid, partid | required | One sub-hitbox ID, or several separated by commas. Include the `b_` or `ob_` prefix. |
| type | t, mob | `SKELETON` | Mythic mob ID or vanilla entity type. Use a Mythic mob for persistent mob variables. |
| inheritfaction | if | `true` | Copy the faction when both caster and summon are Mythic mobs. |
| onSummon | onsummonskill, then | unset | Skill to run once with the new mob as the inherited target. |

The model, part list and type accept placeholders. All named sub-hitboxes must exist. One cast on one target spawns a single mob at the first hitbox and binds it to every listed hitbox. Repeating the cast summons another mob. A missing callback skill or invalid hitbox prevents the summon.

Vanilla entities can receive a callback, but may lack Mythic's `target.*` variable registry. Use [fakechangepart](Skills-Mechanics-fakechangepart) for per-player visuals that require no summoned mob.
