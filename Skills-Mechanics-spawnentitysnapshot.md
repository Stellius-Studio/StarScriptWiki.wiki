## Description
The write counterpart to `getentitysnapshot`: parses a SNBT string (as produced by
`getentitysnapshot`, or hand-authored) and spawns it at the target location.


## Attributes
| Attribute      | Aliases | Description                                                              | Default |
|-----------------|---------|---------------------------------------------------------------------------|---------|
| snapshot         |         | The SNBT string to spawn, resolved fresh per cast                           | none (required) |
| var              |         | Skill-variable name to stash the newly spawned entity under                 | none (not stashed) |
| launchvelocity   |         | Applies this much upward Y velocity to the spawned entity immediately         | none (no velocity applied) |


## Examples
```yaml
Skills:
- getentitysnapshot{var=snapshot} @target
- spawnentitysnapshot{snapshot=<skill.var.snapshot>;launchvelocity=0.5} @targetedLocation{x=100;y=64;z=0}
```


## Aliases
None.
