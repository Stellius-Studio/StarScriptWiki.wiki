## Description
Removes the target player's **secondary** membership in a LuckPerms group. Does not affect
their primary group — see [setlpgroup](Skills-Mechanics-setlpgroup).

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency). See [setlpgroup](Skills-Mechanics-setlpgroup) for the shared
`modifyUser`/async-application note.


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|------------------------------------------|---------|
| group     | g       | The LuckPerms group name to remove       | none (required) |


## Examples
```yaml
RevokeBuilderAccess:
  Skills:
  - removelpgroup{group=builder} @trigger
```


## Aliases
None.


## See Also
- [addlpgroup](Skills-Mechanics-addlpgroup) — the reverse.
- [setlpgroup](Skills-Mechanics-setlpgroup) — primary group instead of secondary membership.
