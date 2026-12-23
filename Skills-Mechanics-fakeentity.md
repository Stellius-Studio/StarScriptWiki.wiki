## Description

Shows a living mob, a full Model Engine model or a single bone to one player at the targeted location. It creates no server entity. The aliases are `spawnfakeentity` and `summonfakeentity`.

Use invisible glowing shulkers for coloured cube outlines. Right-clicks can call a skill with the clicking player as caster and trigger, and the fake entity's location as `@Origin`. The callback must check its own game or application rules.

Requires PacketEvents. See [Per-player fake blocks and entities](Skills-FakeVisuals) for requirements, callback variables, colours, supported entity types and lifecycle details.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| id | | Required entry ID within its group. | none |
| group | | Group used for replacement and cleanup. | `default` |
| viewer | player | `caster`, `self`, `trigger`, an online player's UUID, or their exact name. | `caster` |
| type | t | Spawnable living Bukkit entity type, such as `SHULKER` or `SHEEP`. | `SHULKER` |
| scale | modelscale | Vanilla client scale from `0.0625` through `16`; with `model`, Model Engine scale greater than zero through 64. Supports placeholders. | `1` |
| model | modelid, meg | Optional loaded Model Engine 4 blueprint ID; requires Model Engine and its resource pack. | empty |
| bone | boneid, part | Show only this renderer bone from `model` at the target location. | unset |
| invisible | | Hide the model; it can still have a glowing outline. | `false` |
| glowing | glow | Enable the glowing outline. | `false` |
| color | colour, glowcolor | Minecraft named team colour, such as `GREEN` or `RED`. | `WHITE` |
| duration | ticks, d | Lifetime in server ticks. `0` lasts until removed; negative values are invalid. | `0` |
| oninteract | onclick | Skill called on the viewer's main-hand right-click within six blocks. | none |
| tag | | String passed to the callback as `<skill.var.fake-tag>`. | empty |

Recasting the same viewer, group and ID replaces the model and updates its colour-team membership. Glowing fake entities share one private team per viewer and colour; the team is removed when its last visible member leaves. These models have no server AI, collision, damage, drops or pathfinding, and cannot be MythicMobs entity targets. Use `goto` on real mobs for movement.

Without `model`, a scale other than `1` requires both a Minecraft 1.20.5+ server
and a 1.20.5+ viewer client. It scales the vanilla client model and client hitbox;
there is still no server entity. Unsupported versions or invalid scales fail
without replacing an existing entry. Default scale preserves existing behavior
and sends no extra scale packet. With `model`, scale uses Model Engine instead.
Both variants work in Free and Premium.

Native spawn, metadata, scale and private glow-team packets are queued together
in order. Removal and chunk replay share the viewer's entity delivery budget
(`FakeVisuals.MaxEntityPacketsPerTick`, default 256, minimum 4). Related spawn
packets stay in one tick's batch. With `BundlePackets: true`, server and viewer
client protocols 1.19.4+ use bounded bundles alongside ordinary fake-block
updates. Older protocols keep ordered writes. The lifetime starts when a visual
enters the queue, so a short duration can expire before delivery. Model Engine
batches whole models separately. Single-bone displays count toward StarScript's
entity cap. See the [grouped delivery settings](Skills-FakeVisuals#grouped-packet-delivery).

If a Model Engine model shows fallback items, check the client resource-pack
log. A `version declaration mismatch` in `pack.mcmeta` requires matching
overlay version ranges. This occurred with Model Engine 4.1.0 on 1.21.11;
correcting a separate test pack allowed ordinary models to render and scale.

## Display one bone at a location

```yaml
ShowPlanet:
  Skills:
    - fakeentity{id=planet;model=planets;bone=mars;viewer=trigger;scale=1.5;duration=100} @origin
```

The target location becomes the bone pivot. StarScript sends only the generated item displays for that bone. Its original size and rotation are preserved, with `scale` applied on top. The source model's children and other bones are excluded. A missing bone or a bone without geometry fails without replacing an existing visual.

This mode ignores `type` and has no click hitbox. Omit `animation`, `oninteract` and `invisible=true`. Recast with the same viewer, group and ID to replace the part or use [removefakeentities](Skills-Mechanics-removefakeentities) to clear it. To follow a moving model, use [fakechangepart](Skills-Mechanics-fakechangepart).

## Animations

Use animation or anim to start a clip when spawning a ModelEngine model. Set animationspeed or speed to a playback multiplier greater than zero and at most 100. Use fakeentityanimation or fakeentityanim to play or stop a named clip on an existing fake, using the same id, group, and viewer.

```yaml
- fakeentity{id=guard;model=quest_guard;anim=idle;speed=0.75} @origin
- fakeentityanimation{id=guard;anim=wave;speed=1.5}
- fakeentityanimation{id=guard;anim=wave;stop=true}
```

For the same controls on a real entity's viewer-only replacement, see [entityappearance](Skills-Mechanics-entityappearance#animations).
## Examples

```yaml
ShowMove:
  Skills:
  - fakeentity{id=move-e4;group=board-hints;type=SHULKER;invisible=true;glowing=true;color=GREEN;duration=200;oninteract=ChooseSquare;tag=e4} @Location{world=world;x=10.5;y=65;z=10.5}

ChooseSquare:
  Skills:
  - message{m="You selected <skill.var.fake-tag>."} @self
```

```yaml
ShowLargeSheep:
  Skills:
  - fakeentity{id=large-sheep;type=SHEEP;scale=2;duration=200} @origin
```

## See Also

- [removefakeentities](Skills-Mechanics-removefakeentities): remove models and their colour-team membership.
- [setfakeblock](Skills-Mechanics-setfakeblock): per-player block previews.
- [Per-player fake blocks and entities](Skills-FakeVisuals): callback variables, validation and lifecycle.
