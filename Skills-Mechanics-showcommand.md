## Description
Reverses a previously-registered [`hidecommand`](Skills-Mechanics-hidecommand) rule — e.g. to
reveal a command in tab-complete after a rank-up elsewhere in a script. `path=` and `global=` must
match the original `hidecommand` call exactly (same tokens, same global/per-player scope) for the
rule to be found and removed.

Has no effect if no matching `hidecommand` rule is currently registered.


## Attributes
| Attribute | Aliases | Description                                                          | Default |
|-----------|---------|-------------------------------------------------------------------------|---------|
| path      | cmd     | Space-separated command/subcommand pattern, matched exactly against an existing `hidecommand` rule | none (required) |
| global    |         | Must match the `global=` value the rule was registered with              | false   |


## Examples
```yaml
RevealFaweOnPromotion:
  Skills:
  - 'showcommand{path="worldedit:/ **"} @self'
```
> Cast after a rank-up mechanic elsewhere grants `fawe.tab`, to immediately reveal the commands
> that [`hidecommand`](Skills-Mechanics-hidecommand)'s example hid at join.


## Aliases
None.
