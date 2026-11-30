## Description
Registers a new scoreboard team, or reconfigures it if the id already exists. Every field
except `id=` is optional, and only fields you provide are changed.

Spigot converts the team's display name, prefix and suffix to legacy text. Colors are retained,
but arbitrary fonts and other rich component data are not guaranteed. Paper uses native
components. See [Paper and Spigot](Paper-and-Spigot#text-and-server-list-display).


## Attributes
| Attribute               | Aliases | Description                                                                 | Default |
|--------------------------|---------|---------------------------------------------------------------------------------|---------|
| id                       |         | The team's id                                                                     | none (required) |
| displayname              |         | The team's display name (MiniMessage)                                            | unchanged |
| color                    |         | The team's color, a `ChatColor` name (e.g. `RED`, `AQUA`)                        | unchanged |
| collisionrule            |         | `always`/`never`/`forownteam`/`forotherteams`                                    | unchanged |
| deathmessagevisibility   |         | `always`/`never`/`forownteam`/`forotherteams`                                    | unchanged |
| nametagvisibility        |         | `always`/`never`/`forownteam`/`forotherteams`                                    | unchanged |
| friendlyfire             |         | Whether team members can damage each other                                       | unchanged |
| seefriendlyinvisibles    |         | Whether team members can see each other while invisible                          | unchanged |
| prefix                   |         | The team's nametag prefix (MiniMessage)                                          | unchanged |
| suffix                   |         | The team's nametag suffix (MiniMessage)                                          | unchanged |


`id=`, `displayname=`, `color=`, `prefix=` and `suffix=` are resolved each time the mechanic runs, so they accept placeholders
such as `<caster.name>` or `<skill.var.x>`.


## Examples
```yaml
Skills:
- createteam{id=red_team;displayname="<red>Red Team";color=RED;friendlyfire=false}
```


## Aliases
None.
