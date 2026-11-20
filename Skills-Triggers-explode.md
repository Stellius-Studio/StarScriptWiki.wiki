## Description

Fires for entity explosions through `EntityExplodeEvent` and block explosions through
`BlockExplodeEvent`.

## Config

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| entity | entities | Comma-separated exploding entity types such as `CREEPER,TNT` | any |
| block | blocks, b | [Block matcher](Skills-Scripts#block-matcher-filters) for the source block's captured state | any |
| explosionYield | yield | Block-drop yield as a fraction from `0` to `1`, or a percentage from `0%` to `100%` | the native event's yield |

An `entity` filter selects entity explosions, and a `block` filter selects block explosions.
The source block is read from its captured state because it can already be air when the event
fires.

Yield changes require usable synchronous inline execution. Use `sync=true` with zero delay.
The normal inline default also applies. Delayed bindings and `sync=false` execute after the
native event has completed.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-entity` | The exploding entity's type name, for entity explosions |
| `event-block` | The source block's captured material name, for block explosions |
| `explosion-yield` | A snapshot of the incoming event yield as a fraction, where `0.25` means 25% |

`explosion-yield` records the value before this binding applies its configured override.
Use `explosionYield` to control the native event's yield.

## Examples

Make creeper explosions drop every eligible destroyed block. Omit `entity=CREEPER` to apply
full yield to both entity and block explosions.

```yaml
full_explosion_drops:
  Hidden: true
  Trigger: ~onExplode{entity=CREEPER;explosionYield=100%;sync=true}
  Skills:
  - command{c="say Incoming explosion yield was <skill.var.explosion-yield>"}
```

Set a fractional yield for creeper explosions.

```yaml
creeper_explosion_drops:
  Hidden: true
  Trigger: ~onExplode{entity=CREEPER;yield=0.5;sync=true}
  Skills:
  - command{c="say Creeper block-drop yield set to 50%"}
```
