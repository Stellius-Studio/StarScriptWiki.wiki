## Description
Grants (or explicitly negates, with `value=false`) a raw permission node on the target player
directly through LuckPerms, independent of any group. MythicMobs has no built-in equivalent —
its own `permission` condition is read-only; this is genuinely new mutation surface.

Optionally temporary via `seconds=` — LuckPerms expires the node on its own after that many
seconds, no separate cleanup mechanic needed.

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency). See [setlpgroup](Skills-Mechanics-setlpgroup) for the shared
`modifyUser`/async-application note.


## Attributes
| Attribute | Aliases            | Description                                              | Default |
|-----------|--------------------|-----------------------------------------------------------------|---------|
| node      | permission, p      | The permission node to grant                                     | none (required) |
| value     |                    | `true` to grant, `false` to explicitly negate (deny even if another node would grant it) | true    |
| seconds   |                    | Expires the node after this many seconds; `0` = permanent        | 0       |


## Examples
```yaml
GrantTemporaryFly:
  Skills:
  - addlppermission{node="essentials.fly";seconds=300} @trigger
```
> Grants fly for 5 minutes, then LuckPerms removes it automatically.

```yaml
ExplicitlyDenyBuild:
  Skills:
  - addlppermission{node="worldedit.region.bypass";value=false} @trigger
```


## Aliases
- [x] grantlppermission


## See Also
- [removelppermission](Skills-Mechanics-removelppermission) — the reverse.
- [haslpmeta](Skills-Conditions-haslpmeta) / [islpgroup](Skills-Conditions-islpgroup) — check state instead of mutating it.
