## Description
Sets a scoreboard team's nametag prefix. Registered together with `setteamsuffix` (same
mechanic class, dispatched by which name it's invoked under); see
[setteamsuffix](Skills-Mechanics-setteamsuffix) for the suffix equivalent.

Spigot converts the prefix to legacy text, retaining colors but not guaranteeing custom fonts
or other rich component data. Paper uses a native component. See
[Paper and Spigot](Paper-and-Spigot#text-and-server-list-display).


## Attributes
| Attribute | Aliases | Description                    | Default |
|-----------|---------|-------------------------------------|---------|
| team      |         | The team's id                         | none (required) |
| value     |         | The prefix text (MiniMessage)         | none (required) |


`team=` and `value=` are resolved each time the mechanic runs, so they accept placeholders
such as `<caster.name>` or `<skill.var.x>`.


## Examples
```yaml
Skills:
- setteamprefix{team=red_team;value="<red>[Red] "}
```


## Aliases
None.
