## Description
Overrides the tab-complete suggestions offered at a specific argument position of a command or
subcommand, for any plugin's command, not just StarScript's own `Commands:`-defined ones (which
already have their own simpler `tabcomplete:` map, see [Custom Commands](Skills-CustomCommands)).

`path=` is the same space-separated token pattern `hidecommand` uses (see
[`hidecommand`](Skills-Mechanics-hidecommand) for the full wildcard rules), naming the
command/subcommand tokens that come *before* the argument being completed, e.g. `path="warp"`
overrides the suggestions for the first argument of `/warp <here>`, while `path="warp set"`
overrides the suggestions one level deeper, for `/warp set <here>`.

`values=` is a `|`-separated literal list. Whatever the player has typed so far of that argument
is used as a case-insensitive prefix filter over `values=`, matching how StarScript's own
`Commands:` `tabcomplete:` already behaves.

Live suggestions use Paper's `AsyncTabCompleteEvent` or Spigot's synchronous `TabCompleteEvent`.
This mechanic has no join-time/`PlayerCommandSendEvent` component, unlike `hidecommand`'s
root-visibility half. The same `path=` and `values=` syntax works on either platform; rules
change suggestions, not command permissions. See [Paper and Spigot](Paper-and-Spigot#other-mechanic-details).

Scoped to the cast target by default (`@self`); pass `global=true` to apply the same override to
every player. Casting `setargcomplete` again with the same `path=` (regardless of scope) replaces
the previous `values=` for that path.


## Attributes
| Attribute | Aliases | Description                                                             | Default |
|-----------|---------|----------------------------------------------------------------------------|---------|
| path      | cmd     | Space-separated command/subcommand pattern naming the tokens before the argument | none (required) |
| values    |         | `\|`-separated list of suggestion values                                    | none (required) |
| global    |         | If `true`, applies to every player instead of just the cast target          | false   |


## Examples
```yaml
WarpArgSuggestions:
  Skills:
  - 'setargcomplete{path="warp";values="spawn|mine|shop"} @self ~onJoin{delay=1}'
```
> Typing `/warp <tab>` suggests `spawn`, `mine`, `shop`, even if `/warp` belongs to another
> plugin entirely.

```yaml
WarpSetArgSuggestions:
  Skills:
  - 'setargcomplete{path="warp set";values="north|south|east|west";global=true} @self ~onServerStart'
```
> Typing `/warp set <tab>` (one level deeper than the first example) suggests the four directions,
> for every player.


## Aliases
None.
