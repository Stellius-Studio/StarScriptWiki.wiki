## Description
Tunes a minecart's movement, or gives it a shove. Every field is optional — whichever are
present are applied. Targets the caster (`INoTargetSkill`) or the skill's entity target.

Covers Skript's "max minecart speed", the derailed/flying velocity modifiers, and an
activator-rail-style shake / high-speed derail kick.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| maxspeed  | speed   | `Minecart#setMaxSpeed` (vanilla default `0.4`) | (unchanged) |
| derailmod | derail  | Off-rail drag factor, applied uniformly to X/Y/Z | (unchanged) |
| flymod    | fly     | Airborne drag factor, applied uniformly to X/Y/Z | (unchanged) |
| slowempty |         | `setSlowWhenEmpty(bool)` | (unchanged) |
| push      | shove, kick | `x,y,z` velocity to **add** this tick — a derail kick or activator shake | (none) |


## Examples
```yaml
FastCart:
  Skills:
  - minecartphysics{maxspeed=1.2;slowempty=false} @target

ActivatorShake:
  Skills:
  - minecartphysics{push=0.3,0.4,0} @target
```


## Aliases
`minecart`, `cartphysics`
