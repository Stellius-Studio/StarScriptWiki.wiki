## Description
Sets a scoreboard team's nametag suffix. Registered together with `setteamprefix` (same
mechanic class, dispatched by which name it's invoked under); see
[setteamprefix](Skills-Mechanics-setteamprefix) for the prefix equivalent and full field
reference.

Spigot converts the suffix to legacy text, retaining colors but not guaranteeing custom fonts
or other rich component data. Paper uses a native component. See
[Paper and Spigot](Paper-and-Spigot#text-and-server-list-display).


## Attributes
| Attribute | Aliases | Description                    | Default |
|-----------|---------|-------------------------------------|---------|
| team      |         | The team's id                         | none (required) |
| value     |         | The suffix text (MiniMessage)         | none (required) |


`team=` and `value=` are resolved each time the mechanic runs, so they accept placeholders
such as `<caster.name>` or `<skill.var.x>`.


## Examples
```yaml
Skills:
- setteamsuffix{team=red_team;value=" <gray>[VIP]"}
```


## Aliases
None.
