## Description
Sets the target player's LuckPerms **primary** group. Whether this actually changes their
effective primary group depends on how the server calculates it: some setups derive the
primary group from highest-weight membership rather than the stored value this mechanic writes;
see LuckPerms' own documentation on primary-group calculation methods for the caveat.

Applied via LuckPerms' `UserManager#modifyUser` (loads the user if needed, applies the change,
saves), which resolves asynchronously; this mechanic doesn't block the calling thread waiting for it.

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency). A script using this mechanic without LuckPerms installed logs a warning on load and
the line is skipped (same as any unrecognized mechanic).


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|------------------------------------------|---------|
| group     | g       | The LuckPerms group name to set as primary | none (required) |


## Examples
```yaml
PromoteToVip:
  Skills:
  - setlpgroup{group=vip} @trigger
```


## Aliases
None.


## See Also
- [addlpgroup](Skills-Mechanics-addlpgroup) / [removelpgroup](Skills-Mechanics-removelpgroup): secondary (non-primary) group membership.
- [promote](Skills-Triggers-promote) / [demote](Skills-Triggers-demote): react to LuckPerms' own Track-based rank changes instead of driving them directly.
