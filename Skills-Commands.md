## Introduction
StarScript's admin command, `/starscript` (aliases `/ss`, `/sscript`), permission
`starscript.admin` (default: op).


## /starscript reload
Reloads every script, targeter, and compound trigger definition from disk. Reports how many
scripts loaded and lists any parse/binding errors encountered.

```
/starscript reload
```


## /starscript list
Lists every currently loaded script, with its source file and trigger-binding count.

```
/starscript list
```


## /starscript info \<script>
Shows a script's file path, its registered skill name (usable as `skill{s=<name>}` from other
scripts/mob configs), and every trigger it's bound to.

```
/starscript info WarpToSpawn
```


## /starscript test \<script> [player]
Runs a script immediately, as if its trigger had fired. Useful for testing without waiting for
the real trigger condition. Defaults to the command sender if no player is given (and the sender
is a player); otherwise runs with a spawn-anchored non-entity context.

```
/starscript test WarpToSpawn Notch
```


## /starscript validate [script]

Reads script definitions from disk without replacing loaded scripts, registering commands
or executing skill bodies. Omit the name to check all discovered StarScript definitions.

```text
/ss validate
/ss validate RepairAmount
```

Checks YAML/script parsing, typed command and parameter definitions, duplicate routes,
mechanic/condition/targeter resolution, static skill references, collection configuration,
statically supplied function arguments, and item-rule syntax in item fields. Custom Mythic
registrations are checked after their deferred load pass.

Errors identify a configuration path such as `forge.yml:RepairAmount.Skills[2]`; list indices
are one-based, not physical file line numbers. Dynamic values are checked during execution.
Provider availability, live conditions, targets and third-party behavior still depend on
the runtime. Mythic/addon parsers can also emit their own configuration messages.

## /starscript trace

Execute and record one script cast:

```text
/ss trace RepairPreview Alex
/ss trace last
```

This executes the real script and its side effects. To observe the next normal StarScript
command or event instead, arm a trace:

```text
/ss trace next ForgeRepairCommand Alex
```

Then invoke its command or trigger the event, and read `/ss trace last`. A player sender
defaults to tracing their own casts; console without a player accepts any caster. Each
observer has one pending trace. `/ss trace cancel` cancels it. Pending traces expire after
120 seconds. Arming a trace observes StarScript dispatch, not independent native Mythic casts.

Traces record up to 300 entries over 120 seconds: condition pass/fail, skill-line dispatch,
resolved target UUIDs, nested StarScript calls, and function/collection outcomes. Condition
checks are observed during execution, not re-run. Supported delayed/nested work retains the
trace; read `last` again after it runs. Some native wait/control lines and third-party internal
work do not expose individual trace steps.

`LINE DISPATCHED` means Mythic dispatched the mechanic; it is not proof that every target
was affected. Native mechanics do not consistently expose their final `SkillResult` to this
layer. Function and collection entries report their own outcomes. Trace records are bounded,
in-memory diagnostics and disappear when the plugin stops.

## /starscript debug
Toggles verbose `[debug]`-prefixed dispatch logging (which trigger fired, which script it ran,
delays, skips): the same flag as `config.yml`'s `Debug:` setting, toggleable live without a
restart.

```
/starscript debug
```


## /starscript rollbackbiomes
Reverts EVERY tracked [changebiome](Skills-Mechanics-changebiome) application, permanent ones
included, not just active temporary ones (temporary changes already auto-roll-back on their own;
this is specifically for undoing permanent changes, which nothing else ever reverts
automatically). Intended as a "run this before you remove StarScript" safety net, so no world is
left permanently altered by a mechanic that no longer exists to manage it once the plugin is gone.

Reports how many changes were reverted.

```
/starscript rollbackbiomes
```


## See Also
- [changebiome](Skills-Mechanics-changebiome): the mechanic `rollbackbiomes` reverts.
