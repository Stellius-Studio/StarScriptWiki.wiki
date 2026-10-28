## Description

`~onReload` runs a StarScript script after MythicMobs finishes reloading and
StarScript has loaded its scripts again. Use `source` to listen for a supported
addon instead. Available in Free and Premium.

This is a server event with a virtual caster at the first world's spawn. There
is no player behind `@trigger`. To call a MythicMobs skill, put a `skill{s=...}`
line in a StarScript script and give it the targets that skill needs.

## Attributes

| Attribute | Description | Default |
|---|---|---|
| `source` | Plugin whose reload should trigger the script; names are case-insensitive. | `MythicMobs` |
| `delay` | Extra ticks to wait after the notification. | `0` |

| Source | Short names | When it fires |
|---|---|---|
| `MythicMobs` | `mm` | After `/mm reload` finishes and StarScript reloads its scripts on the next tick. Also covers automatic MythicMobs reloads. |
| `MythicCrucible` | `crucible`, `cruci`, `mmc` | After its reload-completion event, `/crucible reload`, or its reload during a MythicMobs reload. |
| `MythicEnchants` | `enchants`, `mench` | After a successful `reload skills`, `reload configs` or `reload datapack` completion event, and after its reload during a MythicMobs reload. |
| `MythicRPG` | `rpg`, `mrpg` | After `/rpg reload` returns, or after its reload during a MythicMobs reload. |

The addon must be installed and enabled. Standalone command notifications are
deferred until the next tick. Native addon notifications received during a
MythicMobs reload wait until StarScript's new scripts are bound. A command that
also emits the native completion event produces one notification, not two.

A MythicMobs reload can also reload the addons, so scripts listening to those
sources can run during the same reload. Each binding matches only its chosen
source; use separate trigger lines to listen for different plugins. This trigger
does not run on initial startup or on `/ss reload` alone;
use [serverStart](Skills-Triggers-serverStart) for startup work.

## Skill variables

| Variable | Value |
|---|---|
| `<skill.var.event-source>` | Canonical plugin name, such as `MythicCrucible`. |
| `<skill.var.event-reload-kind>` | `ALL`, or `SKILLS`, `CONFIGS`, `DATAPACK` for a MythicEnchants completion event. |

## Examples

Put these in `plugins/StarScript/scripts/reload-hooks.yml`, or a pack's
[`Scripts/` folder](Skills-PackScripts):

```yaml
AfterMythicReload:
  Skills:
  - log{m="MythicMobs and StarScript have reloaded."} ~onReload

AfterCrucibleReload:
  Skills:
  - skill{s=RefreshItemEffects} @onlineplayers ~onReload{source=MythicCrucible}

AfterEnchantsReload:
  Skills:
  - log{m="<skill.var.event-source> reloaded <skill.var.event-reload-kind>."} ~onReload{source=mench}

AfterRpgReload:
  Skills:
  - log{m="MythicRPG has reloaded."} ~onReload{source=MythicRPG}
```

Define `RefreshItemEffects` as your own skill. The newly loaded version of a
script runs after a MythicMobs reload; deleted scripts and definitions that
failed to load do not run.

For MythicEnchants, `~onReload{source=mench}` also covers reloads caused by
MythicMobs and reports `ALL` for those. If you only want one standalone reload
kind, use [`~onMenchReload{kind=SKILLS}`](Skills-Triggers-menchReload). Its variable
is `<skill.var.event-kind>`; `~onReload` uses `<skill.var.event-reload-kind>`.

Do not issue another reload of the same provider from its reload script: that
creates a reload loop. Completion notifications also do not mean every provider
file passed validation; check the console for configuration errors.

Crucible and RPG command observation covers their plugin-owned Bukkit commands,
including aliases and console dispatch. If another plugin replaces the command
executor, StarScript leaves it alone and logs that command observation is
unavailable. Direct Java calls to RPG's reload method have no completion event
and cannot be observed by this trigger.

## See also

- [menchReload](Skills-Triggers-menchReload) for MythicEnchants-specific reload filtering.
- [serverStart](Skills-Triggers-serverStart) for startup initialization.
- [disable](Skills-Triggers-disable) for shutdown cleanup.

`source=StarScript` (alias `ss`) fires after the initial script load and every subsequent script rebind, with `event-reload-kind=scripts-loaded`. All current script bindings are installed before this event. Use inline execution for managed recipe registration. Do not recursively reload scripts from this callback.
