## Description

In StarScript YAML, add `safeteleport=true` to `teleport` or `teleportto`:

```yaml
Skills:
  - teleportto{safeteleport=true;world=world;c=100,65,100;saferadius=4;safevertical=8;var=arrival} @self
  - |-
    message{m="Teleport result: <skill.var.arrival>"} @self
```

StarScript translates this opt-in form to `starteleport` or `starteleportto` while compiling
its skill lines, trigger groups, menu clicks and inline-skill helper lines. Missing/false
`safeteleport` preserves native MythicMobs behavior. In files loaded directly by MythicMobs,
use the explicit `starteleport` or `starteleportto` name. Nested inline skill text should also
use the explicit name.

`starteleport` moves the caster to an entity/location target. `starteleportto` moves the
selected entity to `world` and `c=x,y,z`, or a `location=@targeter`. Standard relative,
target-as-origin, yaw and pitch settings are supported. For caster-to-target teleporting,
preserveyaw/preservepitch default to true. Native spread/unsafe/teleport-flag options are
not part of safe mode; use the bounded search options below.

| Attribute | Description | Default |
| --- | --- | --- |
| saferadius | Horizontal search radius, 0-8 blocks. | 4 |
| safevertical | Vertical search distance, 0-16 blocks. | 8 |
| var | Completion result variable. | teleport |

The exact requested location is checked first. Search then tries nearby block-centered
locations, with a hard limit of 4096 candidates. It checks loaded chunks, world height,
world border, a solid occluding floor, entity headroom, and common damaging/liquid/portal
blocks. It does not generate or load destination chunks. Partial/slab-style floors may be
rejected by the conservative floor rule; entities wider than four blocks or taller than
eight blocks are rejected.

Results are `SUCCESS`, `CANCELLED`, `NO_SAFE_LOCATION`, `INVALID_TARGET`, or `INVALID_CONFIG`.
No safe destination means no teleport. Bukkit's synchronous teleport result is returned;
teleport-event cancellation is honored. A highest-priority listener rejects unsafe
redirected destinations during this operation. Plugins that mutate or un-cancel the event
after that listener can still override its policy and need integration testing.
