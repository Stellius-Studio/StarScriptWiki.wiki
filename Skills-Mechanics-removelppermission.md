## Description
Removes a raw permission node from the target player, undoing
[addlppermission](Skills-Mechanics-addlppermission). Removes the node entirely (not the same as
setting `value=false` on `addlppermission`, which adds an explicit denial node instead of
removing anything).

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency). See [setlpgroup](Skills-Mechanics-setlpgroup) for the shared
`modifyUser`/async-application note.


## Attributes
| Attribute | Aliases            | Description                    | Default |
|-----------|--------------------|---------------------------------------|---------|
| node      | permission, p      | The permission node to remove          | none (required) |


## Examples
```yaml
RevokeTemporaryFly:
  Skills:
  - removelppermission{node="essentials.fly"} @trigger
```


## Aliases
- [x] revokelppermission


## See Also
- [addlppermission](Skills-Mechanics-addlppermission) — the reverse, including `value=false` explicit denial.
