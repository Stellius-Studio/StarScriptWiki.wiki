## Description

Pastes a loaded schematic preview into the real world at its retained position
and current rotation. Aliases: `pastepreview`, `pasteloadedschematic`.
Requires PacketEvents, WorldEdit/FAWE and an active
[loadschematic](Skills-Mechanics-loadschematic) preview. Mythic-resolved sources
also require Mythic Premium; preview and rotation work in both StarScript
editions.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `id` | | Existing preview ID. | `schematic` |
| `group` | | Existing preview group. | `schematics` |
| `viewer` | `player` | `caster`, `self`, `trigger`, online UUID or exact name. A player target overrides this option. | `caster` |
| `pasteid` | `pid` | Static undo-history ID, separate from the preview ID. | source name |
| `duration` | `ticks`, `time`, `d` | Real-paste lifetime before undo; zero keeps the real blocks. | `0` |
| `blockspertick` | `bpt` | Native incremental paste; zero uses its complete paste path. | `0` |
| `chestDropTable` | `chests`, `cdt` | Native chest drop table, subject to placement restrictions below. | empty |
| `trapchestDropTable` | `trapchests`, `tcdt` | Nonempty values are rejected because the current native path does not use this option. | empty |
| `var` | `variable` | Result prefix, nonblank and at most 128 characters. | `schematic` |

ID, group, viewer, duration, BPT and drop-table names accept placeholders.
`pasteid` and `var` are fixed when the mechanic is loaded. `pasteid` accepts
1 through 128 letters, digits, underscores, colons, dots, slashes and hyphens;
it does not expand placeholders.

## Example

These are separate actions. Build while the viewer's preview remains active:

```yaml
PreviewHouse:
  Skills:
  - loadschematic{schem=house;source=mythic;id=house;group=build-preview;center=true;time=2m} @origin

TurnHouse:
  Skills:
  - rotateschematic{id=house;group=build-preview;rotation=90} @self

BuildHouse:
  Skills:
  - pastepreview{id=house;group=build-preview;pasteid=house-build;duration=0;bpt=0} @self

UndoHouse:
  Skills:
  - undoPaste{id=house-build}
```

The paste keeps the loaded placement and rotated shape even if the player has
moved. It rechecks the original file and native mapping; `SCHEMATIC_CHANGED`
requires loading a new preview. Rotation, offsets, centering and air inclusion
come from the stored preview and cannot be replaced by paste attributes.

`loadschematic time=2m` controls preview expiry. `pastepreview duration=0`
keeps the real paste; `duration=30s` requests undo after 600 ticks. These
lifetimes are independent. Pasting leaves the preview active until its
original expiry or [restorefakeblocks](Skills-Mechanics-restorefakeblocks).
Clearing the preview does not undo the real paste.

## Native Mythic paste with FAWE

With FAWE installed, when Mythic can resolve the exact preview source file, this mechanic delegates
to its native `pasteSchematic`, retaining native clipboard, entity and undo
behavior. Mythic Premium is required. StarScript keeps the native
`pasteSchematic`, `schematicPaste`, `fawePaste`, and `wePaste` names available.

Use `bpt=0` for rotated previews, included air, temporary pastes and undo
history. A positive BPT is rejected if rotation is nonzero, air was included,
paste duration is positive, or a chest table was supplied: the native path does not
honor those settings. Its permitted incremental path does not register undo
history.

Native chest filling is allowed only when rotation is zero and the saved
clipboard origin equals the minimum corner. Other placements are rejected
before dispatch. Nonempty trapped-chest tables are rejected because the
current native implementation does not use them.

Choose an explicit literal `pasteid` for later `undoPaste{id=...}`. The default
is the native schematic lookup name. Mythic stores one undo history per ID
globally; another paste with the same ID replaces the previous history.
Registration is asynchronous, so an immediately following `undoPaste` may
run before history becomes available.

## Synchronous WorldEdit paste

With standalone WorldEdit, paste uses the synchronous WorldEdit path even
when Mythic resolves the file. The native Mythic mechanic schedules edits
asynchronously, which standalone WorldEdit rejects. Mythic-resolved files
retain the exact-file check and Mythic Premium requirement, the stored
placement, and the native lookup name as their default undo ID.

With `source=worldedit`, previews can also use a custom schematic directory.
Files that Mythic cannot resolve use this direct path with either provider
and do not require Mythic Premium.

The direct path copies blocks and block entity NBT, excludes entities and
biomes, and requires all destination chunks to already be loaded. It supports
rotation and timed undo. BPT and nonempty chest-table options are rejected
before any edits on this path.
It attempts to register the edit history with Mythic's `undoPaste`; check
`_undo_registered` before relying on manual undo. Without `pasteid`, its undo
ID is the native lookup name for a Mythic-resolved file, or the leaf filename
for a custom file that Mythic cannot resolve.

## Results

For `var=schematic`:

| Variable | Meaning |
| --- | --- |
| `<skill.var.schematic_success>` | `true` on native dispatch or completed direct paste; `false` on failure. |
| `<skill.var.schematic_error>` | Empty on success; error code otherwise. |
| `<skill.var.schematic_status>` | `DISPATCHED`, `APPLIED`, or `FAILED`. |
| `<skill.var.schematic_paste_id>` | Effective undo-history ID. |
| `<skill.var.schematic_undo_registered>` | `pending` for native BPT zero; `false` for native incremental paste; `true`/`false` after direct-path registration. |

`DISPATCHED` means the native asynchronous paste was accepted. It does not
confirm completion; Mythic may still fail during loading or pasting, and this
bridge has no native completion callback. `pending` reports intended undo
registration, not confirmed history. `APPLIED` means the direct WorldEdit
operation returned after applying the paste.

The mechanic also writes the shared `_name`, `_source`, `_rotation`, `_x`,
`_y`, `_z`, `_count`, `_center` and `_pasteair` fields described by
[loadschematic](Skills-Mechanics-loadschematic#limits-and-results). `_count`
describes preview block states rather than measured real-world changes.
Paste does not refresh the preview's `_ticks` result.

## Failure results

| Error | Meaning |
| --- | --- |
| `PREVIEW_NOT_FOUND` | Preview is missing, expired or cleared for that viewer/group/ID. |
| `PREVIEW_SOURCE_MISSING` | Preview has no stored schematic source. |
| `SCHEMATIC_CHANGED` | Source file metadata or native resolution changed. |
| `REQUIRES_PREMIUM` | A Mythic-resolved source requires Mythic Premium. |
| `NATIVE_INCREMENTAL_OPTIONS_UNSUPPORTED` | Positive BPT with rotation, included air, positive paste duration, or a chest table. |
| `NATIVE_CHEST_PLACEMENT_UNSUPPORTED` | Chest table with rotated preview or saved origin outside the minimum corner. |
| `NATIVE_TRAP_CHESTS_UNSUPPORTED` | Nonempty trapped-chest table unsupported by the native path. |
| `MYTHIC_PASTE_OPTIONS_UNAVAILABLE` | Native BPT or drop-table options requested for a synchronous WorldEdit paste. |
| `MYTHIC_PASTE_UNAVAILABLE` | Native bridge API could not be used. |
| `CHUNK_NOT_LOADED` | Direct paste destination includes unloaded chunks. |
| `OUT_OF_WORLD` | Direct destination exceeds coordinate or build-height bounds. |
| `SCHEMATIC_PASTE_FAILED` | Direct WorldEdit operation failed; rollback was attempted. |

Invalid configuration and targets also fail. File-read, provider and
bounding-volume errors use the same codes as
[loadschematic](Skills-Mechanics-loadschematic#failure-results).

## See Also

- [loadschematic](Skills-Mechanics-loadschematic): source selection, placement and air settings.
- [rotateschematic](Skills-Mechanics-rotateschematic): adjust the loaded orientation with placeholders.
- [restorefakeblocks](Skills-Mechanics-restorefakeblocks): clear the viewer's preview without undoing the real paste.
