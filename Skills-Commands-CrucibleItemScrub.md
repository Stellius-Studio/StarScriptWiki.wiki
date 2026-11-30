## Description

`/ss crucible scrub` checks existing items against the versions loaded by MythicCrucible.
Use it after changing an item definition and increasing its `ItemUpdater.Version`.
The command uses Crucible's item lookup, version comparison, and preservation settings.
It is available in Free and Premium with MythicCrucible enabled and requires `starscript.admin`.

## Commands

| Command | Behavior |
|---------|----------|
| `/ss crucible scrub` | Preview the full scan and count eligible stacks. |
| `/ss crucible scrub preview players` | Check player inventories and saved player data. |
| `/ss crucible scrub preview chunks` | Check items stored in existing chunks. |
| `/ss crucible scrub apply all` | Update eligible items and back up the originals. |
| `/ss crucible scrub status` | Show progress, eligible stacks, updates, skips, and errors. |
| `/ss crucible scrub cancel` | Stop the scan. Updates already applied remain in place. |

`preview` and `apply` accept `players`, `chunks`, and `all`. Omitting the scope uses `all`.
Only one scrub runs at a time. Use `/ss crucible scrub preview` again after applying to check
whether any eligible stacks remain.

The server console reports progress about every 10 seconds. The report shows processed
players, region headers read, discovered chunks processed, the current chunk when active,
and item totals. The discovered chunk count grows as more region headers are read.

The scrub reads one region header at a time and spreads chunk inventories and equipment
across ticks. Each chunk slice checks up to 32 slots or holders and yields when it reaches
its time budget between checks. An individual item and its nested contents are processed together.

## What the scrub checks

- Online player inventories, armor, offhand, cursor, and ender chests.
- Offline player inventory, armor, offhand, and ender chests in the server's UUID `.dat` files.
- Loaded and saved chunks in each loaded world. This covers block containers, entity
  inventories such as chest minecarts, chest boats, and donkey packs, plus equipment,
  dropped items, item frames, and item displays.
- Items stored inside bundles, shulkers, and Crucible bags in those locations.

A preview can load existing chunks. Both modes use normal chunk loading and skip
containers with an active loot table. Close open Crucible bags before scanning their owners
so the command can work from the saved bag contents.

The scan covers the server's native inventories and loaded worlds. Plugin-specific storage
in separate databases or files requires that plugin's own migration.

## Backups and preservation

`apply` saves originals under `plugins/StarScript/item-scrub-backups/` before replacing them.
Each run has its own directory. `players/` holds original offline `.dat` files and `slots.jsonl`
records changed live slots with their locations and serialized original stacks.

Stack sizes and nested inventory contents are retained. The replacement uses Crucible's
preservation settings for enchantments, trims, levels, augments, and supported item components.
Online items use their player's context when Crucible refreshes lore. Chunk items and offline
items use a neutral context. World changes persist through the normal world save process.

## See Also

- [Commands](Skills-Commands)
