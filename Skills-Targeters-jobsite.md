## Description
For each targeted entity, the location of its real vanilla job site: a villager's claimed
workstation, read directly from the entity's brain memory (`JOB_SITE`). There's no block scanning
and no hardcoded profession-to-block table, so this is exact for whatever profession the entity
has, present or future, because it reads what Minecraft itself is already tracking.

Falls back to `POTENTIAL_JOB_SITE` when `JOB_SITE` is unset. A villager walking toward a
workstation it hasn't yet officially claimed sets a potential site first, so without this
fallback `@jobsite` would return nothing during that claiming window even though the villager
clearly has a destination in mind.

Entities with neither memory set (no profession, or a professionless/unemployed villager)
contribute no location, so unlike most location targeters, output count can be less than input
count.


## Attributes
None. `@jobsite` inherits its entity targets from the skill line's own targeter; it has no
config of its own.


## Examples
```yaml
# Send an unemployed villager toward its claimed (or pending) workstation.
GuideVillagerToWork:
  Skills:
  - message{m="Go to your job site!"} @jobsite @target
```


## Aliases
None.


## See Also
- [nearestblock](Skills-Targeters-nearestblock): a generic block scan, if you need a workstation-like block for a non-villager entity.
- [Targeters](Skills-Targeters): how built-in and custom targeters work together.
