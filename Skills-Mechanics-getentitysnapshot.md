## Description
Captures the target entity's full NBT as a SNBT string into a skill variable, via the server's
`Entity#createSnapshot()` API. Strips tags that would make a raw snapshot unsafe to respawn
elsewhere (`UUID`, world UUID tags, Paper origin tags, `Pos`, and any `generic.follow_range`
attribute modifier). Intended for relocating an entity rather than duplicating it.


## Attributes
| Attribute | Aliases | Description                                                | Default |
|-----------|---------|-----------------------------------------------------------------|---------|
| var       |         | Skill-variable name to store the resulting SNBT string in           | none (required) |
| delete    |         | If true, removes the captured entity from the world after snapshotting | true |


## Examples
```yaml
Skills:
- getentitysnapshot{var=snapshot} @target
- spawnentitysnapshot{snapshot=<skill.var.snapshot>} @targetedLocation{x=100;y=64;z=0}
```


## Aliases
None.
