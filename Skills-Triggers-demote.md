## Description
Fires when a player is demoted down a LuckPerms **Track** — driven by LuckPerms' own
`UserDemoteEvent`. Symmetric with [promote](Skills-Triggers-promote); see that page for the
shared config/variables/requirements.


## Config
| Attribute | Description                                              | Default    |
|-----------|-----------------------------------------------------------|------------|
| track     | Only fire for demotions on this track                     | (any track) |


## Skill Variables
| Variable          | Description                                       |
|--------------------|----------------------------------------------------|
| event-track        | The name of the track the demotion happened on     |
| event-group-from   | The group the player was demoted FROM              |
| event-group-to     | The group the player was demoted TO (empty if removed from the track entirely) |


## Examples
```yaml
AnnounceDemotion:
  Skills:
  - 'message{m="<red>You have been demoted to <skill.var.event-group-to>."} @self ~onDemote{track=default}'
```


## See Also
- [promote](Skills-Triggers-promote) — the reverse direction, and the full LuckPerms requirements note.
- [permissionUpdate](Skills-Triggers-permissionUpdate) — the broader "anything about this player's permissions changed" trigger.
