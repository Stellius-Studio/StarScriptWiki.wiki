## Introduction
Any script can register its own real Bukkit `/command` via a `Commands:` list (or a single
`Command:` map for just one). Explicit invocation runs the script's full `Skills:` list, the
same as `skill{s=Name}` or `/starscript test`.

Commands can also declare [typed arguments](#typed-arguments), with automatic validation,
usage messages and completion. Commands without argument declarations retain raw handling.

```yaml
MyScript:
  Commands:
  - name: vip
    permission: starscript.vip
    aliases: [v]
    cooldown: 10
    console: false
    usage: "/vip <player>"
    tabcomplete:
      1: "@players"
      2: "gold|diamond|emerald"
  Skills:
  - message{m="<gold>VIP command used by <trigger.name>! Args: <skill.var.args>"} @self
```

A script can register more than one command by listing multiple entries under `Commands:`.


## Fields
| Field | Description | Default |
|-------|-------------|---------|
| name | Command root, optional literal subcommands, and optional shorthand arguments. | Required |
| permission | Required permission node to run it. Omit for no permission check. | (none) |
| aliases | A single alias string, or a list of them. | (none) |
| cooldown | Seconds between uses, per sender (player UUID, or a shared console cooldown). `0` = no cooldown. | `0` |
| console | Whether console can run this command. `false` restricts it to players only. | `true` |
| tabcomplete | Map of argument position (1-based) → suggestions. Accepts `@players` (online player names), a YAML list, or a literal list separated by `\|` or `,` (e.g. `"gold,diamond,emerald"`). Placeholders are resolved for the player typing, and a list variable such as `<caster.var.pets>` is expanded into its elements. | (none) |
| usage | MiniMessage usage message. `<skill.var.usage>` exposes it with tags stripped. Invalid typed arguments show it automatically. Raw commands decide when to display it. | Generated from argument declarations, otherwise `/<name>` |
| description | MiniMessage description shown in `/help`. | (none) |
| no-permission | MiniMessage sent to a sender lacking `permission`. Placeholders resolve for players. The command stays hidden from tab-complete for players without the node. | `You do not have permission to use this command.` |
| arguments | Ordered typed argument definitions. `[]` explicitly enforces no arguments. | Raw arguments unless the name declares shorthand arguments |


## Skill variables
Every script command execution exposes these, readable via `<skill.var.NAME>`:

| Variable | Description |
|----------|-------------|
| sender-name | The command sender's name (player name, or `"CONSOLE"` for console) |
| args | The full argument string, space-joined |
| arg-count | Number of arguments passed |
| arg-1, arg-2, ... | Each individual argument, 1-indexed |
| command, route, route-count, route-1, ... | Which declared command route ran; see [Route variables](#route-variables) |
| usage | This command's usage string (the `usage:` field, or `/<name>` if unset) |

The caster/trigger context is the player who ran the command, or a spawn-anchored non-entity
context if run from console.


## Example: enforcing argument count with `usage=`
```yaml
GiveVipGift:
  Commands:
  - name: vipgift
    permission: starscript.vip
    usage: "/vipgift <player>"
  Skills:
  - message{m="<red>Usage: <skill.var.usage>"} @self ?CompareValues{val1=<skill.var.arg-count>;val2=1;op=!=}
  - message{m="<gold>Gift sent to <skill.var.arg-1>!"} @self ?CompareValues{val1=<skill.var.arg-count>;val2=1;op=EQUALS}
```
For raw commands, the pattern is: check `<skill.var.arg-count>`
yourself (MythicMobs' generic `CompareValues` condition works well here) and message back
`<skill.var.usage>` when it doesn't match what the command expects.


## Notes
- A command name that collides with another plugin's command is handled by Bukkit's normal
  command-registration precedence (last-registered/fallback-prefixed), same as any two plugins
  both defining `/vip`. Pick distinctive names to avoid this.
- Cooldown is enforced per-sender: each player (by UUID) has an independent cooldown; all console
  invocations share one cooldown slot.
- Raw commands offer suggestions for positions listed in `tabcomplete:`. Typed commands
  generate suggestions from types, defaults and choices unless overridden.


## Typed arguments

```yaml
ForgeRepairCommand:
  Commands:
  - name: forge repair
    permission: forge.repair
    console: false
    cooldown: 2
    arguments:
    - name: recipient
      type: player
    - name: amount
      type: int
      default: 2
      min: 1
      max: 5
  Skills:
  - |-
    message{m="Repair request: <skill.var.arg-amount> points."} @Value{var=arg-recipient;targetself=true}
```

Accepts `/forge repair Alex` or `/forge repair Alex 5`. Invalid players, non-integer amounts,
out-of-range values, missing required arguments and extra arguments fail before the script
or command cooldown starts. `@Value` resolves the typed player; `targetself=true` permits
selecting the sender.

Several scripts may share a root, such as `forge repair` and `forge inspect`. The longest
matching literal route wins, with its own permission and cooldown. Duplicate routes are
errors. Aliases refer to the shared root. `tabcomplete:` positions start at `1` after the
literal subcommands for typed routes.

| Argument field | Description | Default |
|----------------|-------------|---------|
| name | Named variable suffix; use lowercase names consistently. | Required |
| type | Type below. | `text` |
| optional | Permit omission; required arguments must come first. | True when a default is present |
| default | Value used when omitted, converted and checked like supplied input. | None |
| min, max | Inclusive numeric bounds; durations use seconds. | None |
| choices | Allowed values, compared case-insensitively. YAML list or `fast\|slow`. | None |
| greedy | Join remaining words into one text argument; must be last. | `false` |

| Type | Input |
|------|-------|
| `text` | One word or quoted text; greedy text accepts remaining words. |
| `int` | Exact 32-bit integer value. |
| `decimal` | Finite number. |
| `boolean` | `true` or `false`. |
| `player` | Exact online player name or UUID. |
| `offlineplayer` | Cached name or explicit UUID; no blocking name lookup. |
| `uuid` | UUID string. |
| `duration` | Seconds or units such as `2m30s`, `10t`, `500ms`, `1h`, `1d`; stored as seconds. |
| `item` | Shared resolver ID: vanilla, MythicItem, Crucible, Nexo or ItemsAdder; stored as an item snapshot. |
| `list`, `map` | JSON list/object. Map keys are strings. |
| `list<int>`, `map<int>` | Validate elements/map values against the declared type; nesting is supported. |
| `any` | Any value; command input starts as text. |

Type aliases: `string`, `integer`, `number`/`float`/`double`, `bool`, `offline-player`,
`array`, `object`/`dictionary`.

Quotes group text, for example `/forge label "Display Name"`. Escape the active quote or
a backslash with a backslash. JSON with spaces can be enclosed in single quotes, such as
`'["Iron Ingot", "Gold Ingot"]'`.

Automatic completion includes routes, player names, booleans, choices, defaults and IDs
exposed by installed item providers. Results are limited to 100 matching suggestions.

Shorthand is also supported:

```yaml
Command:
  name: 'forge inspect <recipient:player> [amount:int=2]'
```

`<name:type>` is required; `[name:type]` is optional; `[name:type=value]` supplies a default.
Use `arguments:` for bounds, choices or greedy text. Do not declare arguments in both forms
on one command. A bare root with no declaration retains raw handling; use `arguments: []`
to explicitly reject arguments.

### Named variables

Typed commands add `arg-<name>` variables and an `arguments` map. Omitted optional values
without defaults are absent individually and null in the map. Read text with
`<skill.var.arg-amount>`; pass `$arg-recipient` or `$arguments` into collection/function
mechanics to retain the datatype. Native item variables use Mythic's item representation;
use `var:arg-item` in StarScript item resolver fields instead of displaying the item variable
as text.

Original `args`, `arg-count` and `arg-1` variables retain Bukkit's raw tokens, including
literal subcommands. Named arguments also feed matching [Parameters](Skills-Functions).

### Route variables

When several routes share one root, the script can tell which one ran without counting
positional arguments. Route variables describe the *declared* literal words, never what the
sender typed, so they are separate from the `arg-*` fields and are always set (even on a
single-route or raw command, where they are empty / `0`).

| Variable | Value for `/forge rename <name:text>` |
|----------|----------------------------------------|
| command | `forge` (the root name) |
| route | `rename` (all declared literals joined by a space; empty for the bare root) |
| route-count | `1` |
| route-1, route-2, ... | `rename` (each declared literal, 1-indexed, in declared casing) |

```yaml
ForgeCommands:
  Commands:
  - name: forge rename <name:text>
  - name: forge improve [level:int=1]
  Skills:
  - skill{s=ForgeRename} ?CompareValues{val1=<skill.var.route-1>;val2=rename;op=EQUALS}
  - skill{s=ForgeImprove} ?CompareValues{val1=<skill.var.route-1>;val2=improve;op=EQUALS}
```

Matching of the typed word is case-insensitive, but `route-1` always carries the declared
spelling, so comparing against it is safe. These variables are additive: `arg-*`, `args`
and `arg-count` are unchanged.

## See Also

- [Skills That Give Back a Result](Skills-Functions)
- [Lists and named values](Skills-Mechanics-collection)
- [Complete command and function example](Examples-CommandFunctions)
- [Scripts](Skills-Scripts): the full script file format `Commands:` is one part of.
- [`/starscript test`](Skills-Commands#starscript-test-script-player): runs a script directly without needing its own registered command.
