## Description
Sets a scoreboard team's color, which also drives its members' nametag/glow color.


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|-------------------------------------------|---------|
| team      |         | The team's id                               | none (required) |
| color     |         | A `ChatColor` name (e.g. `RED`, `AQUA`)     | none (required) |


`team=` and `color=` are resolved each time the mechanic runs, so they accept placeholders
such as `<caster.name>` or `<skill.var.x>`.


## Examples
```yaml
Skills:
- setteamcolor{team=red_team;color=RED}
```


## Aliases
None.
