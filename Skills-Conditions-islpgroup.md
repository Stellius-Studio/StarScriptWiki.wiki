## Description
True if the caster (a real online player) is a member of a given LuckPerms group — checked via
LuckPerms' own "effective" group inheritance, the same logic LuckPerms uses for permission
checks. This means a member of a group that INHERITS from `group=` also passes, not just direct
assignment (e.g. if `mvp` inherits from `vip`, a player only ever placed in `mvp` still passes
`islpgroup{group=vip}`).

False (not an error) if the caster isn't a real connected player, or isn't a LuckPerms-tracked
user.

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency).


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|------------------------------------------|---------|
| group     | g       | The LuckPerms group name to check         | none (required) |


## Examples
```yaml
Skills:
- message{m="<gold>Welcome, VIP!"} @trigger ?islpgroup{group=vip}
```


## Aliases
None.


## See Also
- [haslpmeta](Skills-Conditions-haslpmeta) — check an arbitrary meta value instead of group membership.
- [setlpgroup](Skills-Mechanics-setlpgroup) / [addlpgroup](Skills-Mechanics-addlpgroup) / [removelpgroup](Skills-Mechanics-removelpgroup) — mutate group membership.
- [promote](Skills-Triggers-promote) / [demote](Skills-Triggers-demote) — react to group changes as they happen.
