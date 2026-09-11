## Setup

Offline inventory inspection/editing uses the same portable inventory format as
[serializeplayerdata](Skills-Mechanics-serializeplayerdata). Enable this in StarScript's
config before restarting:

```yaml
OfflineInventories:
  Enabled: true
```

A clean logout saves the main inventory, armor, offhand, held slot and ender chest. Only a
recorded offline snapshot is editable. Players without one must join and log out first.
While a player is online, their saved record is marked unavailable so a server crash cannot
make an older logout inventory editable.

```yaml
Skills:
  - openplayerinventory{player=var:arg-player;offline=true;edit=false;var=view}
  - openenderchest{player=var:arg-player;offline=true;edit=true;var=view}
```

The referenced variable can be a typed offlineplayer argument. Cached names and UUIDs also
work. Online players use the existing live inventory view; offline players use snapshots.
The default `offline=false` retains the original online-only behavior.

## Offline editor controls

The editor is a staff copy/replace tool. Click an item in your own bottom inventory to
select a copy. Left-click a top slot to replace it with that copy, or right-click to clear
it. With no selected copy, left-click also clears. Your own items remain unchanged. Shift
clicks, dragging, number-key transfers and item withdrawal are blocked. Read-only views
block changes entirely. This tool grants item creation/editing power; use a separate staff
permission for edit routes.

Every edit is committed before the visible snapshot changes. A failed or conflicting save
closes the editor; reopen it to inspect the persisted state. One editor per offline owner is
allowed, with concurrent read-only views refreshed after successful edits. Main inventory
slots are 0-35, armor 36-39 (boots through helmet), and offhand 40. Remaining display slots
are protected. Ender chest slots are 0-26.

On join, open snapshot views for that owner close. Only sections actually edited are
restored; XP, health, location, effects, PDC and other unrelated player state are not restored
from the logout snapshot. The player file is saved before the pending edit is cleared. A
failed restore or acknowledgement blocks that login and keeps the pending record for retry,
rather than admitting the player with uncertain inventory state.

## Results and limits

The `var` prefix defaults to `inventory`. Results include `SUCCESS`, `OFFLINE`, `DISABLED`,
`NO_OFFLINE_SNAPSHOT`, `BUSY`, `OPEN_CANCELLED`, `INVALID_TARGET`, and `STORAGE_ERROR`.

Records live under the player's UUID at `starscript.offline-inventory` in `script_data`.
Back up this data with the player files. Keep pending edits until their owners rejoin;
disabling this feature leaves them unapplied. Do not mix this service with another plugin
that replaces the same inventory during login/logout without integration testing.

This lifecycle supports one server. Shared SQL does not make its player/editor locks
cross-server locks; proxy-wide inventory synchronization needs its own ownership protocol.
Snapshot copies are for administration, not survival item trading. Arbitrary offline
statistics/player-data editing and direct editing of uncaptured player files are outside
this feature.

Snapshot records share the transaction value limit of 1 MB. Oversized logout snapshots
remain unavailable for offline editing and log a capture error; ordinary player inventory
files remain authoritative.
