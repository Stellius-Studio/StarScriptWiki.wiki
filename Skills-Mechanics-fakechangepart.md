# fakechangepart

Use `fakechangepart` (alias `fakepart`) to put a single bone from one Model Engine blueprint into an empty bone on a live model. Each player can see a different part in the same slot. This works in Free and Premium with Model Engine 4, PacketEvents and a client resource pack containing the models.

## Put a planet in a ghost slot

Give the display model an empty group called `g_slot` in Blockbench. Model Engine exposes the ghost bone as `slot`. Attach the display model to a mob as usual. On that mob, use these lines to show the player who interacted with it a planet for ten seconds.

```yaml
PlanetStand:
  Type: ARMOR_STAND
  Skills:
    - model{mid=orrery} @self ~onSpawn
    - fakechangepart{m=orrery;p=slot;nm=planets;np=mars;audience=@trigger;duration=200} @self ~onInteract
```

The outer targeter chooses the entity wearing `orrery`. The audience chooses the players who see Mars. To assign different planets from a skill, supply a placeholder such as `np=<skill.var.planet>`. Each cast resolves one source bone for the selected viewers.

If the player is also the caster, use `viewer=trigger` or `audience=@self`. MythicMobs can filter the caster out of `@trigger` when `TargetSelf` is disabled. You can also allow the caster for one audience with `audience=@trigger{targetself=true}`.

```yaml
ShowSaturn:
  Skills:
    - fakechangepart{m=orrery;p=slot;nm=planets;np=saturn;viewer=trigger;scale=1.25} @self

ClearPlanet:
  Skills:
    - fakechangepart{m=orrery;p=slot;clear=true;viewer=trigger} @self
```

## Attributes

| Attribute | Aliases | Default | Meaning |
| --- | --- | --- | --- |
| model | m, mid, modelid | required | ID of the model attached to the skill target. |
| part | p, pid, partid | required | Exact ID of an empty destination bone. |
| newmodel | nm, nmid, newmodelid | required for display | Loaded blueprint that supplies the item geometry. |
| newpart | np, npid, newpartid | required for display | One renderable bone on the source blueprint. |
| audience | | `@trigger` | Mythic audience resolved at cast time, such as `@PlayersInRadius{r=12}`. |
| viewer | | unset | Use this instead of `audience` for one player by exact name, UUID, `caster`, `self` or `trigger`. |
| scale | | `1` | Size multiplier greater than zero and at most 64. |
| duration | d, ticks | `0` | Lifetime in ticks. Zero keeps it until cleared or removed. |
| clear | remove | `false` | Remove the selected viewers' part from this slot. |

## How the display behaves

StarScript reads only the requested bone's generated items. Each item uses a private item display. No source model, descendants, seats, extra mobs or click hitboxes are spawned. The destination supplies position, rotation and animated scale. Animate the host bone to move the part. Source animations do not run.

The slot belongs to the viewer, host entity, host model and bone. Recasting replaces that viewer's previous part. Missing source geometry or an occupied destination fails without replacing the existing display. If the model later fills the slot itself, the private display retires.

Leaving tracking range hides the part. Returning restores it while its lifetime is active. Removing the host or its model, quitting, respawning or changing worlds clears the attachment. The packet and entity limits under [FakeVisuals](Skills-FakeVisuals) apply.

For a fixed location, use [fakeentity with bone](Skills-Mechanics-fakeentity#display-one-bone-at-a-location). For a real mob bound to a sub-hitbox, use [ssbindhitbox](Skills-Mechanics-ssbindhitbox).
