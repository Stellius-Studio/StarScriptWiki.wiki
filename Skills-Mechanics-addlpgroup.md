## Description
Adds the target player to a LuckPerms group as a **secondary** (non-primary) membership. Use
[setlpgroup](Skills-Mechanics-setlpgroup) instead to change the primary group.

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency). See [setlpgroup](Skills-Mechanics-setlpgroup) for the shared
`modifyUser`/async-application note.


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|------------------------------------------|---------|
| group     | g       | The LuckPerms group name to add          | none (required) |


## Examples
```yaml
GrantBuilderAccess:
  Skills:
  - addlpgroup{group=builder} @trigger
```


## Aliases
None.


## See Also
- [removelpgroup](Skills-Mechanics-removelpgroup) — the reverse.
- [setlpgroup](Skills-Mechanics-setlpgroup) — primary group instead of secondary membership.
- [islpgroup](Skills-Conditions-islpgroup) — check membership before/after.
