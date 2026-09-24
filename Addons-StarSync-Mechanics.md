# StarSync Script Mechanics

**[StarSync](Addons-StarSync) is an entirely optional addon.** The mechanics and conditions on this page belong to its integration; StarScript's core scripting and native player-data mechanics work without StarSync.

To use these hooks, install StarSync, enable `integrations.starscript: true` in its `server.yml`, and install compatible StarScript and MythicMobs builds. The hooks work in StarScript scripts and MythicMobs skills with either StarSync backend variant. They require StarScript even when StarSync runs standalone; standalone StarSync synchronization itself does not require StarScript.

Mechanics use the targeted player, or the caster if the caster is a player and no player is targeted. Parameters accept placeholders. Transfers, saves, and inspections finish asynchronously; check their result variables before starting work that depends on them.

## Mechanics

| Mechanic | Parameters | Purpose |
| --- | --- | --- |
| `starsynctransfer` | Required `server`; optional placement fields below; `prefix=sync` | Transfer the player to another server. |
| `starsynctransferlocation` | Required `server`, `world`, `x`, `y`, `z`; optional `yaw=0`, `pitch=0`, `prefix=sync` | Transfer the player to specific destination coordinates. |
| `starsynccheckpoint` | `prefix=sync`, `cooldown=20` | Save the player's current group character. |
| `starsyncsave` | Same as `starsynccheckpoint` | Alias for checkpointing. |
| `starsyncstatus` | `prefix=sync` | Set variables describing the player's local status. |
| `starsyncinspect` | `prefix=sync` | Read the latest recorded transfer ID and stage. |

`starsynctransfer` also accepts `world`, `x`, `y`, `z`, `yaw`, and `pitch`. When `world` is supplied, all three coordinates are required. The server must be configured in StarSync and the world must exist there. Coordinates and angles must be valid for that destination. Existing StarScript `connect`, `transfer`, and `transferplayer` mechanics do not replace a StarSync transfer request.

To save a checkpoint, the player must be alive, ready, and not transferring, with a settled inventory cursor. Saving closes the open inventory. The cooldown is in ticks, from 1 through 72000, and is shared by both save aliases. Only one checkpoint can be pending per player. A checkpoint saves progress; it does not reset the character or unlock a blocked one. In required SQL mode, MySQL must confirm the save before it reports success. Async SQL history may appear later.

## Result Variables

`prefix` defaults to `sync`. It can contain up to 48 letters, digits, or underscores and must start with a letter or underscore. For example, `prefix=save` writes `<skill.var.save_status>`. These are text values in the current skill, not persistent player variables or global PlaceholderAPI placeholders.

`starsyncstatus` immediately writes:

| Suffix | Value |
| --- | --- |
| `_ready` | `true` or `false` for local gameplay readiness. |
| `_transferring` | `true` or `false` for a local pending/frozen transfer. |
| `_state` | `READY`, `LOADING`, `TRANSFERRING`, `OFFLINE`, or `UNAVAILABLE`. |
| `_server`, `_group`, `_network` | Local StarSync identifiers. |

Local status describes what this server knows. A transfer can briefly report both ready and transferring before gameplay is frozen. A blocked character can remain `LOADING`; use `starsyncinspect` and the server log for more detail.

Accepted requests start with `_status=PENDING` and `_done=false`, with empty `_error` and `_message` values. When the request finishes:

| Operation | Completion fields |
| --- | --- |
| Checkpoint | `_status=SAVED`, `_snapshot_id`, `_revision`, `_component_bytes`, `_done=true`. |
| Transfer | `_status=COMMITTED` or `FAILED`, `_transfer_id`, `_stage`, `_message`, `_done=true`. |
| Inspect | `_status=COMPLETE`, `_transfer_id`, `_stage`, `_message`, `_done=true`. No recorded transfer yields an empty ID and stage `NONE`. |
| Exceptional failure | `_status=ERROR`, `_error`, `_done=true`. |

Mechanic `SUCCESS` means the request was accepted, not that it finished. The next skill line will usually still see `PENDING`. If readiness or cooldown checks reject a request, old result variables are left unchanged. Do not mistake those old values for a new result, and use separate prefixes for requests that overlap.

Results stop updating if the addon shuts down. The skill does not continue on the destination server after a transfer. Plugin integrations that need to act on arrival should wait for `StarSyncReadyEvent`.

## Conditions

| Condition | Match |
| --- | --- |
| `starsyncready` | Player is locally ready. |
| `starsynctransferring` | Player has a local pending/frozen transfer. |
| `starsyncstate{state=READY}` | Case-insensitive local state match. |
| `starsyncserver{server=survival-a}` | Exact local server identifier. |
| `starsyncgroup{group=survival}` | Exact local group identifier. |

Conditions require a player and a running local StarSync backend. Server, group, and state parameters support placeholders. These conditions do not check whether a remote server is healthy or let a save or transfer bypass readiness checks.

## Examples

```yaml
TravelToArena:
  Conditions:
    - starsyncready true
    - starsynctransferring false
  Skills:
    - starsynctransferlocation{server=arena-a;world=arena;x=12;y=80;z=-4;yaw=90} @self

ReadSyncStatus:
  Skills:
    - starsyncstatus{prefix=local} @self
    - message{m="Character state - <skill.var.local_state>"} @self

SaveCharacter:
  Conditions:
    - starsyncready true
    - starsynctransferring false
  Skills:
    - starsynccheckpoint{prefix=save;cooldown=100} @self
```

For saves and inspections, wait and check `_done` before reading the final result. A fixed delay alone does not guarantee completion. These mechanics transfer player data, not Mythic entities, pets, mounts, or active mob skills.
