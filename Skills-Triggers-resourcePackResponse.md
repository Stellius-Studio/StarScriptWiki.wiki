## Description
Fires when a player's client responds to a resource pack — accepted, declined, downloaded,
failed, etc. — with the specific pack's own id exposed, so a script can tell which pack a
response belongs to when several are sent independently (see
[sendresourcepack](Skills-Mechanics-sendresourcepack)'s `id=`).

Not a Bukkit event — Bukkit's own `PlayerResourcePackStatusEvent` (the [resourcePack](Skills-Triggers-resourcePack)
trigger) predates 1.20.3's multi-pack stacking and only ever reports one status per player, with
no way to tell which pack it was for. This trigger listens to the raw response packet directly
via PacketEvents instead, which does carry the pack id.

### Requirements
Needs the [PacketEvents](https://github.com/retrooper/packetevents) plugin installed alongside
StarScript (soft dependency — StarScript boots fine without it, this trigger just never fires).
A script using `~onResourcePackResponse` without PacketEvents installed logs a warning on load
and the binding is skipped.


## Config
| Attribute | Description                                                                  | Default |
|-----------|-------------------------------------------------------------------------------------|---------|
| id        | Only fire for responses to the pack with this id (matching `sendresourcepack`'s own `id=`) | (any pack) |
| status    | Only fire for this response status (`ACCEPTED`, `DECLINED`, `DOWNLOADED`, `SUCCESSFULLY_LOADED`, `FAILED_DOWNLOAD`, `FAILED_RELOAD`, `INVALID_URL`, `DISCARDED`) | (any status) |


## Skill Variables
| Variable | Description |
|----------|-------------|
| event-pack-id | The responding pack's id (empty on clients older than 1.20.3, which don't send one) |
| event-status | The response status |


## Examples
```yaml
# Tracks acceptance of a specific pack sent with sendresourcepack{...;id=cosmetics;...}
CosmeticsPackAccepted:
  Skills:
  - message{m="<green>Cosmetics pack loaded!"} @trigger ~onResourcePackResponse{id=cosmetics;status=SUCCESSFULLY_LOADED}
```

```yaml
# Removes a required pack that failed, rather than leaving the player stuck on a failed prompt
RetryFailedPack:
  Skills:
  - removeresourcepack{id=cosmetics} @trigger
  - message{m="<red>Pack failed to load, removed."} @trigger
  ~onResourcePackResponse{id=cosmetics;status=FAILED_DOWNLOAD}
```


## See Also
- [resourcePack](Skills-Triggers-resourcePack) — the Bukkit-event equivalent, single-status only, no pack id, no PacketEvents needed.
- [sendresourcepack](Skills-Mechanics-sendresourcepack) / [removeresourcepack](Skills-Mechanics-removeresourcepack) — send/remove packs by id.
