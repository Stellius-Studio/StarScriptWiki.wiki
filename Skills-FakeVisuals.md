# Per-player fake blocks and entities

These mechanics show a player client-only blocks and mobs. They never change the real world or create a Bukkit entity. PacketEvents must be installed separately. Use a PacketEvents build supporting your Minecraft version; 26.3 requires PacketEvents 2.14.0 or newer.

Mechanic references: [setfakeblock / fakeblock](Skills-Mechanics-setfakeblock), [loadschematic](Skills-Mechanics-loadschematic), [rotateschematic](Skills-Mechanics-rotateschematic), [fakeentity](Skills-Mechanics-fakeentity), [showstructurebounds](Skills-Mechanics-showstructurebounds), [restorefakeblocks](Skills-Mechanics-restorefakeblocks), and [removefakeentities](Skills-Mechanics-removefakeentities). The separate [pasteschematicpreview](Skills-Mechanics-pasteschematicpreview) mechanic turns a loaded preview into a real world paste.

Paper and Spigot both have implementations. Spigot observes sent chunk packets and entity
viewers instead of relying on Paper-only helpers. Use the same script syntax and keep the
PacketEvents/server versions compatible; see [Paper and Spigot](Paper-and-Spigot#biomes-and-packetevents).

## Map a live WorldEdit selection

[showselection](Skills-Mechanics-showselection) retains up to 32768 selected
non-air positions and displays invisible glowing shulkers at the selection's
existing coordinates. Default optimization removes enclosed markers, merges
eligible solid groups, and keeps nearby detail within a marker budget.
Bounding corners show the selection's extent. `optimize=false` restores one
marker per non-air block. Larger selections, scan limits and unloaded chunks
use corner fallback without loading chunks. Bind the selection-change
triggers to remap after wand, command or plugin changes, and use
[hideselection](Skills-Mechanics-hideselection) to cancel scans and remove markers.

`showselection{style=structure}` shows a cuboid outline without a non-air scan.
With default `renderer=auto;hideanchor=true`, eligible viewers receive native
bounds when their anchors can be concealed in existing opaque enclosures;
otherwise the outline uses 12 white packet display edges. The standalone
[showstructurebounds](Skills-Mechanics-showstructurebounds) accepts corners,
regions or size/offset without WorldEdit. Native rendering uses Creative
game-master or Spectator visibility rules, concealed fake anchors and vanilla limits;
display edges work in Survival too. Neither renderer changes game mode or
permissions.

## Show a fake block

```yaml
  - fakeblock{id=selected;group=board-preview;block=gold_block;duration=100} @Location{world=world;x=10;y=64;z=10}
```

`setfakeblock` remains an alias-compatible name, including the existing `setfakeblock{block=stone}` syntax. `block` accepts Bukkit block data, such as `oak_stairs[facing=north]`. `material` is an alias for `block`.

The location target determines where the block appears. The casting player is the default viewer. Set `viewer=<player UUID or name>` to show it to another player, or use `viewer=trigger`. The viewer must be online and in that world. A location in a chunk the viewer has not received is retained and displayed when that chunk arrives.

`id` identifies the visual inside its `group` (default `default`). Omitting a block ID uses the world and block coordinates as its ID. Recasting the same group and ID replaces that viewer's previous entry, even at a different location. At a shared block position, the newest fake block replaces the previous entry rather than stacking them.

`duration` is in server ticks; `0` means until removed. Negative durations are invalid. Block overlays queue refreshes every 20 ticks and replay after chunk reloads. Updates are grouped by chunk section and paced per viewer. Real block updates can briefly become visible while refreshes wait for delivery. The client can predict collision from the fake block, while server physics and interactions continue to use the real block. Use these for visual previews, not authoritative collision or protection.

## Preview a schematic

With WorldEdit or FAWE installed alongside PacketEvents, use
[loadschematic](Skills-Mechanics-loadschematic) to show a saved schematic as a
temporary block preview:

```yaml
  - loadschematic{schem=house.schem;source=worldedit;id=house;group=build-preview;time=10s} @origin
  - rotateschematic{id=house;group=build-preview;rotation=90} @self
  - restorefakeblocks{id=house;group=build-preview} @self
```

The default `source=auto` first resolves MythicMobs schematics, then WorldEdit's
configured directory. Mythic-resolved sources default to Mythic's centering;
`source=worldedit` retains saved-origin placement. Explicit `center` and the
legacy `respectorigin` options select placement; do not combine them.
`rotateschematic` turns the loaded preview around its original anchor without
resetting expiry, and its angle accepts placeholders. The whole preview shares
one ID and group for replacement and cleanup. The 32768 bounding-volume guard
is separate from the viewer's block-overlay limit, which defaults to 32768.
Only block states are previewed; entities and block entity NBT are excluded.

To build the current shape, call
`pastepreview{id=house;group=build-preview;pasteid=house-build;bpt=0} @self`
while it remains active. This separate action changes real blocks at the
retained position and rotation. It uses native Mythic paste when Mythic can
resolve the same source, retaining that mechanic's Mythic Premium requirement.
Custom WorldEdit sources use the direct paste path described in its reference.

## Show a fake entity

```yaml
  - fakeentity{id=move-e4;group=board-hints;type=SHULKER;invisible=true;glowing=true;color=GREEN;duration=200;oninteract=ChooseSquare;tag=e4} @Location{world=world;x=10.5;y=65;z=10.5}
```

`spawnfakeentity` and `summonfakeentity` are aliases. `id` is required. `group`, `viewer`, and `duration` have the same meaning as for fake blocks. Recasting replaces the old entity and updates its colour-team membership, using a fresh network ID so a delayed click cannot select the replacement.

`type` accepts spawnable living Bukkit entity types, including `SHULKER`, `SHEEP`, and `ARMOR_STAND`. Players, dropped items, projectiles, and display entities require additional type-specific data and are not accepted by this mechanic. These are static client models with no server AI, damage, drops, pathfinding, or server collision. They cannot be used as MythicMobs entity targets. Use `goto` on real mobs as usual.

`invisible` and `glowing` default to `false`. `color` defaults to `WHITE` and accepts Minecraft named team colours: `BLACK`, `DARK_BLUE`, `DARK_GREEN`, `DARK_AQUA`, `DARK_RED`, `DARK_PURPLE`, `GOLD`, `GRAY`, `DARK_GRAY`, `BLUE`, `GREEN`, `AQUA`, `RED`, `LIGHT_PURPLE`, `YELLOW`, `WHITE`. Invisible glowing shulkers provide cube outlines. Glowing fake entities share one private team per viewer and colour; the team is removed when its last visible member leaves. Team colour packets are sent only to the viewer and do not change the server scoreboard or real mobs' teams.

### Display a single Model Engine bone

Use [fakeentity with bone](Skills-Mechanics-fakeentity#display-one-bone-at-a-location) at a fixed location, or [fakechangepart](Skills-Mechanics-fakechangepart) to follow an empty bone on the targeted mob. Only the selected part's generated items are sent. Each item display uses the viewer's entity budget. The viewer needs the matching resource pack.

```yaml
- fakeentity{id=preview;model=planets;bone=mars;viewer=trigger} @origin
- fakechangepart{m=orrery;p=slot;nm=planets;np=mars;audience=@trigger} @self
```

### Scale a fake entity

```yaml
  - fakeentity{id=large-sheep;type=SHEEP;scale=2;duration=200} @Location{world=world;x=10.5;y=65;z=10.5}
```

`scale` (alias `modelscale`) defaults to `1` and accepts placeholders. Without
`model`, it scales the vanilla client model and client hitbox, from `0.0625`
(1/16) through `16`. A non-default scale requires both a Minecraft 1.20.5+
server and a 1.20.5+ viewer client. Unsupported versions or invalid scales fail
without replacing the existing visual. Default scale sends no extra attribute
packet. Server collision and physics continue to use the real world.

With `model=<blueprint ID>`, the same option scales a Model Engine model instead
and retains its range greater than zero through 64. This requires Model Engine
4 and its resource pack. The hidden native packet mob supplies the existing
click hitbox; it does not gain a model-shaped server hitbox. Both ordinary and
modeled packet entities work in Free and Premium.

## Handle right-clicks

`oninteract` (alias `onclick`) names a skill to run on a main-hand right-click. The clicking player becomes its caster and trigger; `@Origin` is the fake entity's location. The callback receives:

| Variable | Value |
| --- | --- |
| `<skill.var.fake-id>` | Visual ID |
| `<skill.var.fake-group>` | Group |
| `<skill.var.fake-tag>` | Optional `tag` string supplied at creation |
| `<skill.var.fake-type>` | Namespaced entity type |

```yaml
ChooseSquare:
  Skills:
  - message{m="You selected <skill.var.fake-tag>."} @self
```

Callbacks resolve the skill at click time and do not retain the original cast's local variables. Use `tag` or storage for application context. Removed, expired, replaced, wrong-world, other-viewer, and more-than-six-block-away clicks do not run callbacks. Duplicate interaction packets are suppressed. The callback must still check application rules such as membership, current turn, ownership, and whether the move is legal. MobChess routes marker clicks through its normal destination handler.

## Remove visuals

```yaml
  - removefakeentities{group=board-hints} @self
  - restorefakeblocks{id=selected;group=board-preview} @self
  - restorefakeblock @Location{world=world;x=10;y=64;z=10}
```

Cleanup mechanics accept player entity targets, so `@UUID`, `@PlayersInRadius`, or `@self` chooses whose visuals to remove. Without a target, `viewer` or the caster is used. A group selects that viewer's whole group; an ID selects matching entries, optionally limited to a group. Use `all=true` explicitly to clear all entries of that kind. Restoration sends the **current real block data** and block entity data such as sign text, including any world changes made since the fake block was shown.

Aliases: `removefakeentity`, `clearfakeentities`, `clearfakeblocks`, `removefakeblock`.

All visuals clear on script reload, plugin shutdown, world change, respawn, and disconnect. They are not saved across sessions. Chunk unload hides entities, and chunk reload replays unexpired visuals. Recreate previews after a script reload if needed.

## Grouped packet delivery

Individual `fakeblock` casts and bulk block previews use the same queued section
updates. Fake entity spawns, metadata, optional scale attributes, glow teams and
removals also use a per-viewer queue. Related spawn packets remain together in
one tick's batch. Replacing or removing a visual before it is shown discards its
obsolete queued spawn. Acceptance means work was queued, rather than that the
client acknowledged displaying it. Lifetime starts when accepted, so a very
short-lived visual can expire before it reaches the client.

Ordinary block and vanilla entity packets share an ordered flush each viewer
tick. When `BundlePackets` is enabled and both server and viewer client support
Minecraft 1.19.4+ bundles, each bundle contains at most 512 child packets. Older
protocols and disabled bundling keep ordered writes and the shared flush; a
missing PacketEvents user falls back to normal sends. Bundle delimiters are
additional framing and do not consume block-change or entity lifecycle budgets.
Restored block-entity NBT is submitted after its block-state batch to preserve
ordering; these sends can cause extra flushes.

For whole models, Model Engine manages its model and bone packets separately. They are outside
StarScript's entity packet cap; StarScript submits the hidden native anchor
before model creation, which can add flushes. Restored block entity NBT is sent
separately through Bukkit and shares the block packet-count budget.

StarLog uses the bulk block API when available, replacing its moving preview
with one stable viewer-owned group. It prepares rows in bounded steps, preserves
the previous accepted window if a replacement is rejected, and retains the
individual-block fallback for older StarScript. This affects preview delivery;
the rollback still requires explicit confirmation and current-state rechecks.

Limits are configured in `config.yml` and loaded on startup:

```yaml
FakeVisuals:
  MaxBlocksPerPlayer: 32768
  MaxEntitiesPerPlayer: 32768
  MaxEntityPacketsPerTick: 256
  BundlePackets: true
  MaxBlockChangesPerTick: 32768
  MaxBlockPacketsPerTick: 8
  MaxBlockStateBytesPerTick: 262144
```

The limits are independent per player. `MaxEntityPacketsPerTick` limits native
entity lifecycle packets, with a minimum of 4 so a complete spawn group can
progress. It is independent of the active entity count and block budgets.
The default active entity capacity is 32768; an existing explicit smaller
setting, such as 256, remains effective. Large entity groups can take many
ticks to appear or clear while the packet queue drains.
Block replacement checks the final active count, including retained overlays
from other previews. Pending restorations have a separate bounded capacity, so
wait for cleanup to drain before retrying a rejected moving preview. Invalid
materials, entity types, colours, IDs, or durations fail without replacing an
existing visual. The rest of StarScript remains usable without PacketEvents;
these mechanics are registered only when it is present. Schematic previews
additionally require WorldEdit or FAWE.

Fake blocks, schematic previews, refreshes and normal restoration share the
block delivery budgets. Updates in each 16 by 16 by 16 chunk section use one
multi-block-change packet, carrying up to 4096 block states. Section packets
join the ordinary block/entity batch described above.
`MaxBlockChangesPerTick` limits block-state changes.
`MaxBlockStateBytesPerTick` limits the estimated uncompressed server-protocol
section block-state payload before protocol translation. Its default is 256 KiB
per viewer per tick, with a minimum of 32 bytes. That estimate excludes network
framing, compression and restored block entity NBT; final client network
traffic also depends on those factors and translation.
`MaxBlockPacketsPerTick` includes both section packets and restored block entity
packets such as sign text; restoration NBT uses this shared packet-count budget.
Explicit smaller settings remain effective until changed and the server is
restarted.

With the defaults, no competing updates and a payload within the byte budget,
a section-aligned 32 by 32 by 32 preview sends 32768 block states in eight
section packets in one tick, plus bundle framing when enabled. Unaligned or
sparse previews can touch more sections and
take additional ticks. Smaller change or byte limits can also split sections
across ticks. Repeated changes at one queued position collapse to the latest
desired state. Cleanup can take several ticks. Shutdown sends remaining
grouped restorations before disabling the service.

Schematic lifetime starts when the cast is accepted. With a large configured
block limit and a short lifetime, some queued blocks can expire before being
shown. A rapid sequence of moving previews can also be rejected while old
visible positions are still waiting for restoration. Allow that queue to drain
before retrying.

To capture reusable real-world block-state data, see
[mapblocks](Skills-Mechanics-mapblocks). Capture does not require PacketEvents
and does not display a fake visual.
