## Description
The counterpart to [`captureentity`](Skills-Mechanics-captureentity): reads a carrier item's
captured snapshot, spawns the entity back at the target location with every stored trait intact
(name, slime size, frog/axolotl variant, tamed owner, age, …), and consumes one carrier from the
source slot.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| slot      | from, var, variable | Where the carrier item is: `var:NAME` (a skill variable, matching `captureentity`'s `var=`), `hand` / `mainhand`, `offhand`, `trigger` (the triggering item), or a numeric player-inventory index | hand |
| consume   | take    | `true` decrements the carrier stack by one on release; `false` leaves it untouched (the script decides what an empty carrier looks like) | true |
| cancelifoccupied | checkspace | `true` fails with `CONDITION_FAILED` if the target block isn't passable (so an entity isn't released into a wall) | false |


## Examples
```yaml
ReleaseFromHand:
  Skills:
  - releaseentity{slot=hand;cancelifoccupied=true} @Origin

ReleaseFromVariable:
  Skills:
  - captureentity{var=mob} @target
  # ... later ...
  - releaseentity{slot=var:mob;at=@Origin} @self
```


## Notes
- Fails with `INVALID_TARGET` if the resolved item carries no capture payload.


## Aliases
`itemtoentity`, `unbucketentity`
