## Description
Fires when a player is promoted up a LuckPerms **Track** (a defined rank ladder, e.g.
`default: member -> vip -> mvp`) — driven by LuckPerms' own `UserPromoteEvent`.

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency). A script using `~onPromote` without LuckPerms installed logs a warning on load and
the binding is skipped. Same off-thread-callback caution as
[permissionUpdate](Skills-Triggers-permissionUpdate).


## Config
| Attribute | Description                                              | Default    |
|-----------|-----------------------------------------------------------|------------|
| track     | Only fire for promotions on this track                    | (any track) |


## Skill Variables
| Variable          | Description                                       |
|--------------------|----------------------------------------------------|
| event-track        | The name of the track the promotion happened on    |
| event-group-from   | The group the player was promoted FROM (empty if they weren't already on the track) |
| event-group-to     | The group the player was promoted TO               |


## Examples
```yaml
AnnouncePromotion:
  Skills:
  - 'message{m="<green>You have been promoted to <skill.var.event-group-to>!"} @self ~onPromote{track=default}'
  - 'broadcast{m="<gold><trigger.name> was promoted to <skill.var.event-group-to>!"} ~onPromote{track=default}'
```


## See Also
- [demote](Skills-Triggers-demote) — the reverse direction.
- [permissionUpdate](Skills-Triggers-permissionUpdate) — the broader "anything about this player's permissions changed" trigger.
- [setlpgroup](Skills-Mechanics-setlpgroup) — changes a player's primary group directly (not track-based).
