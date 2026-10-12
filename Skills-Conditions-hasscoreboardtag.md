## Description
True if the caster has the given vanilla scoreboard tag (as set via the `/tag` command or
`Entity#addScoreboardTag`). Works on any entity, not just players.

Use `sshasscoreboardtag` to select this StarScript caster condition explicitly. MythicMobs
registers its own native `hasscoreboardtag` condition, which keeps priority for that name.


## Attributes
| Attribute | Aliases | Description               | Default |
|-----------|---------|-------------------------------|---------|
| tag       |         | The scoreboard tag to check for | (empty) |


## Examples
```yaml
Skills:
- message{m="has tag"} @trigger ?sshasscoreboardtag{tag=KilledBoss1}
```


## Aliases
`sshasscoreboardtag`
