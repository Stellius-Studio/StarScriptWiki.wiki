## Description
Registers a standing rule that hides a command — or one specific subcommand path — from
tab-complete, for any plugin's commands, not just StarScript's own (e.g. WorldEdit's `//`
commands, or one specific subcommand of a large plugin like `/mm mobs spawn`).

`path=` is a space-separated token pattern matched against the typed command, lowercase,
without the leading `/`:
- A plain path with no space (e.g. `path="worldedit:/"`) matches only the root command, and is
  enforced against the join-time command list Minecraft's client caches (so the command
  disappears from tab-complete everywhere, including as a bare root suggestion).
- A path with multiple tokens (e.g. `path="mm mobs spawn"`) matches only that exact subcommand
  depth, leaving sibling subcommands (`/mm mobs list`, `/mm reload`, ...) untouched.
- `*` matches exactly one token at that position: `path="worldedit:/ *"` hides every direct
  subcommand of `/worldedit:/` (but not deeper ones).
- `**` (as the last token) matches any remaining depth: `path="worldedit:/ **"` hides `/worldedit:/`
  and everything under it, at any depth.

Root-level rules are enforced via Paper's `PlayerCommandSendEvent` (fired on join and whenever the
client's command list is recalculated); subcommand-depth rules are enforced live via
`AsyncTabCompleteEvent`, since Bukkit's command-list event has no visibility into subcommand
structure. This is why a single mechanic accepts both shapes of `path=` rather than being
root-only.

By default the rule is scoped to the cast target (`@self` for the usual `~onConnect` case, or any
other single-player target). Pass `global=true` to hide the command for every player instead —
useful for a command you never want anyone tab-completing, regardless of permission.

Gate visibility by permission using this mechanic's own `Conditions:` (a plain MythicMobs
`permission` condition works exactly as it does on any other mechanic) — `hidecommand` itself has
no permission-awareness beyond what the cast's conditions already provide.

Reversed by [`showcommand`](Skills-Mechanics-showcommand), which removes a rule matching the same
`path=`/`global=` exactly.


## Attributes
| Attribute | Aliases | Description                                                                 | Default |
|-----------|---------|------------------------------------------------------------------------------|---------|
| path      | cmd     | Space-separated command/subcommand pattern (`*`/`**` wildcards supported)     | none (required) |
| global    |         | If `true`, hides the command for every player instead of just the cast target | false   |


## Examples
```yaml
HideFaweFromNonStaff:
  Skills:
  - 'hidecommand{path="worldedit:/ **"} @self ~onConnect'
    Conditions:
    - 'permission{p=fawe.tab} false'
```
> Hides every WorldEdit `//` subcommand from tab-complete for players who lack `fawe.tab` —
> they can still run the commands if they otherwise have permission, they just won't see them
> listed. Staff with `fawe.tab` keep seeing everything.

```yaml
HideOneMobsSubcommand:
  Skills:
  - 'hidecommand{path="mm mobs spawn";global=true} @Server ~onServerStart'
```
> Hides only `/mm mobs spawn` from every player's tab-complete, leaving the rest of `/mm`
> untouched.


## Aliases
None.
