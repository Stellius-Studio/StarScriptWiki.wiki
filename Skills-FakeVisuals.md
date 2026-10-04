# Per-player fake blocks and entities

These mechanics show a player client-only blocks and mobs. They never change the real world or create a Bukkit entity. PacketEvents must be installed separately. Use a PacketEvents build supporting your Minecraft version; 26.3 requires PacketEvents 2.14.0 or newer.

Mechanic references: [setfakeblock / fakeblock](Skills-Mechanics-setfakeblock), [fakeentity](Skills-Mechanics-fakeentity), [restorefakeblocks](Skills-Mechanics-restorefakeblocks), and [removefakeentities](Skills-Mechanics-removefakeentities).

Paper and Spigot both have implementations. Spigot observes sent chunk packets and entity
viewers instead of relying on Paper-only helpers. Use the same script syntax and keep the
PacketEvents/server versions compatible; see [Paper and Spigot](Paper-and-Spigot#biomes-and-packetevents).

## Show a fake block

```yaml
  - fakeblock{id=selected;group=board-preview;block=gold_block;duration=100} @Location{world=world;x=10;y=64;z=10}
```

`setfakeblock` remains an alias-compatible name, including the existing `setfakeblock{block=stone}` syntax. `block` accepts Bukkit block data, such as `oak_stairs[facing=north]`. `material` is an alias for `block`.

The location target determines where the block appears. The casting player is the default viewer. Set `viewer=<player UUID or name>` to show it to another player, or use `viewer=trigger`. The viewer must be online and in that world. A location in a chunk the viewer has not received is retained and displayed when that chunk arrives.

`id` identifies the visual inside its `group` (default `default`). Omitting a block ID uses the world and block coordinates as its ID. Recasting the same group and ID replaces that viewer's previous entry, even at a different location. At a shared block position, the newest fake block replaces the previous entry rather than stacking them.

`duration` is in server ticks; `0` means until removed. Negative durations are invalid. Block overlays refresh once per second and after chunk reloads. Real block updates can briefly become visible between refreshes. The client can predict collision from the fake block, while server physics and interactions continue to use the real block. Use these for visual previews, not authoritative collision or protection.

## Show a fake entity

```yaml
  - fakeentity{id=move-e4;group=board-hints;type=SHULKER;invisible=true;glowing=true;color=GREEN;duration=200;oninteract=ChooseSquare;tag=e4} @Location{world=world;x=10.5;y=65;z=10.5}
```

`spawnfakeentity` and `summonfakeentity` are aliases. `id` is required. `group`, `viewer`, and `duration` have the same meaning as for fake blocks. Recasting replaces the old entity and its colour team, using a fresh network ID so a delayed click cannot select the replacement.

`type` accepts spawnable living Bukkit entity types, including `SHULKER`, `SHEEP`, and `ARMOR_STAND`. Players, dropped items, projectiles, and display entities require additional type-specific data and are not accepted by this mechanic. These are static client models with no server AI, damage, drops, pathfinding, or server collision. They cannot be used as MythicMobs entity targets. Use `goto` on real mobs as usual.

`invisible` and `glowing` default to `false`. `color` defaults to `WHITE` and accepts Minecraft named team colours: `BLACK`, `DARK_BLUE`, `DARK_GREEN`, `DARK_AQUA`, `DARK_RED`, `DARK_PURPLE`, `GOLD`, `GRAY`, `DARK_GRAY`, `BLUE`, `GREEN`, `AQUA`, `RED`, `LIGHT_PURPLE`, `YELLOW`, `WHITE`. Invisible glowing shulkers provide cube outlines. Team colour packets are sent only to the viewer and do not change the server scoreboard or real mobs' teams.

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

Limits are configured in `config.yml` and loaded on startup:

```yaml
FakeVisuals:
  MaxBlocksPerPlayer: 1024
  MaxEntitiesPerPlayer: 256
```

The limits are independent per player. Replacing an existing entry remains possible at the limit. Invalid materials, entity types, colours, IDs, or durations fail without replacing an existing visual. The rest of StarScript remains usable without PacketEvents; these mechanics are registered only when it is present.
