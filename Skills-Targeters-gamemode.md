## Description
Every online player whose game mode matches `mode=`/`modes=`. This is a server-wide filter with
no radius scoping, a shortcut for gamemode-conditional skill lines without a separate condition
check.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| mode | modes | A single gamemode or CSV list (e.g. `modes=SURVIVAL,ADVENTURE`) | `SURVIVAL` |


## Examples
```yaml
WarnCreativePlayers:
  Skills:
  - message{m="<yellow>Reminder: you're in creative mode"} @gamemode{mode=CREATIVE}
```


## Aliases
None.


## See Also
- [Targeters](Skills-Targeters): how built-in and custom targeters work together.
