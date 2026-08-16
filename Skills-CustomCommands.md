## Introduction
Any script can register its own real Bukkit `/command` via a `Commands:` list (or a single
`Command:` map for just one) — explicit invocation runs the script's full `Skills:` list, the
same as `skill{s=Name}` or `/starscript test`.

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
  - message{m="<gold>VIP command used by <trigger.name>! Args: <skill.var.args>"} @trigger
```

A script can register more than one command by listing multiple entries under `Commands:`.


## Fields
| Field | Description | Default |
|-------|-------------|---------|
| name | The command's name (`/name`). Required. | none (required) |
| permission | Required permission node to run it. Omit for no permission check. | (none) |
| aliases | A single alias string, or a list of them. | (none) |
| cooldown | Seconds between uses, per sender (player UUID, or a shared console cooldown). `0` = no cooldown. | `0` |
| console | Whether console can run this command. `false` restricts it to players only. | `true` |
| tabcomplete | Map of argument position (1-based) → suggestion. Either `@players` (online player names) or a `\|`-separated literal list (e.g. `"gold\|diamond\|emerald"`). | (none) |
| usage | The usage string shown for this command (e.g. by `/help`, and readable in-script as `<skill.var.usage>`). StarScript itself never enforces argument count or auto-shows this on bad syntax — the script decides what "bad syntax" means and can message the sender with `<skill.var.usage>` itself (see example below). | `/<name>` |


## Skill variables
Every script command execution exposes these, readable via `<skill.var.NAME>`:

| Variable | Description |
|----------|-------------|
| sender-name | The command sender's name (player name, or `"CONSOLE"` for console) |
| args | The full argument string, space-joined |
| arg-count | Number of arguments passed |
| arg-1, arg-2, ... | Each individual argument, 1-indexed |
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
  - message{m="<red>Usage: <skill.var.usage>"} @trigger ?CompareValues{val1=<skill.var.arg-count>;val2=1;op=!=}
  - message{m="<gold>Gift sent to <skill.var.arg-1>!"} @trigger ?CompareValues{val1=<skill.var.arg-count>;val2=1;op=EQUALS}
```
StarScript doesn't auto-validate argument count, so the pattern is: check `<skill.var.arg-count>`
yourself (MythicMobs' generic `CompareValues` condition works well here) and message back
`<skill.var.usage>` when it doesn't match what the command expects.


## Notes
- A command name that collides with another plugin's command is handled by Bukkit's normal
  command-registration precedence (last-registered/fallback-prefixed) — same as any two plugins
  both defining `/vip`. Pick distinctive names to avoid this.
- Cooldown is enforced per-sender: each player (by UUID) has an independent cooldown; all console
  invocations share one cooldown slot.
- Tab completion only offers suggestions for argument positions listed in `tabcomplete:` — any
  other position returns no suggestions.


## See Also
- [Scripts](Skills-Scripts) — the full script file format `Commands:` is one part of.
- [`/starscript test`](Skills-Commands#starscript-test-script-player) — runs a script directly without needing its own registered command.
