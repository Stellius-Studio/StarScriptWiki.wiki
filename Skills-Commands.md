## Introduction
StarScript's admin command, `/starscript` (aliases `/ss`, `/sscript`), permission
`starscript.admin` (default: op).


## /starscript reload
Reloads every script, targeter, and compound trigger definition from disk. Reports how many
scripts loaded and lists any parse/binding errors encountered.

Manual reloading is available in both editions. StarScript Premium can also
[reload automatically after YAML files change](Auto-Reload).

Also checks `biome-effects.yml` and reports world biome definitions that need a server restart.
With PacketEvents installed, reloads the separate client visual profiles and reports invalid
settings. Invalid configuration keeps the last successfully loaded profiles. Connected players
receive changed definitions after [refreshbiomeprofiles](Skills-Mechanics-refreshbiomeprofiles)
or reconnecting; see [Biome Visual Profiles](Examples-BiomeProfiles) for the full workflow.

The real biomes used by [setbiome](Skills-Mechanics-setbiome), such as `enchanted:plains`,
are registered before worlds load. Player refreshes do not update those world definitions.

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

Validation also checks whether conditions, mechanics and targeters support the context where they are
used. It checks caster, trigger, entity-target and location-target conditions, menu icon
conditions, inline targeter filters, and mechanics paired with explicit targeters. For example,
`damage{a=1} @origin` is reported because `damage` needs an entity and `@origin` selects a
location. The error includes the configuration path and the supported contexts.

Targeter checks include addon targeters, fallback targeters and each selector's own inline
conditions. Unknown names are reported even inside fallbacks. Running `/ss validate` without
a script name also reads YAML targeter definitions under `scripts/targeters/` and the matching
Mythic pack folders. It checks their base selectors, duplicate names and per-entity conditions.
These definitions combine entities, so a location-only base such as `Origin` is an error.
Their separate `conditions:` lists must support evaluation on an entity without skill metadata.

Mythic's supported conversions remain valid: a location condition can check an entity's
location, and a location mechanic can run at entity targets. Mechanics that require no target
are also accepted. Inherited targets, mixed target types and mechanics with custom dispatch
may require a runtime-only check instead of an error. Applicability checks inspect registered
interfaces without evaluating conditions, resolving live targets or executing mechanics.

Mythic 5.13 metadata-only conditions are accepted for trigger and target checks as well as
caster checks. Conditions that only accept a skill caster can also be used in entity-only
filters on Mythic 5.13.1 or newer; 5.13.0 does not dispatch those filters that way.

Errors identify a configuration path such as `forge.yml:RepairAmount.Skills[2]`; list indices
are one-based, not physical file line numbers. Dynamic values are checked during execution.
Provider availability, live conditions, targets and third-party behavior still depend on
the runtime. Mythic/addon parsers can also emit their own configuration messages.

## /ss crucible scrub
Preview or update versioned MythicCrucible items in player data and existing chunks.
See [Crucible item scrub](Skills-Commands-CrucibleItemScrub) for coverage and backups.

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

## /starscript editor

Use [Studio](Web-Editor) to edit scripts in a browser and open its profiler or
[Live debug](Live-Debug) view. The feature must be enabled in configuration and the
server restarted first; enabling it does not start the webserver on boot.

```text
/ss editor
/ss editor start
/ss editor status
/ss editor stop
```

In-game, `/ss editor` starts the listener if needed and sends a private one-use login
link. From console it starts the listener without printing a login secret. Login links
and the bundled panel require Premium. The `start`, `stop` and `status` server controls
are available in either edition when editor access is enabled. All require `starscript.admin`.

| Command | Purpose |
|---------|---------|
| `/ss editor read` | Issue a read-only link without editing, reload, profiling or live debugging. |
| `/ss editor revoke` | Revoke your own pending links and browser sessions. |
| `/ss editor revokeall` | Revoke all players' links and sessions; also works from console. |

The listener shuts down after inactivity. An idle open tab or background readout does
not keep it running. Start it again and obtain a new link to reconnect. Studio preserves
local unsaved drafts for recovery; see [Web Editor](Web-Editor) for limits and settings.

## Premium development commands

| Command | Purpose |
|---------|---------|
| `/ss create <event\|command\|function> <ScriptName>` | Creates a starter YAML file without overwriting an existing file. |
| `/ss find <text...>` | Searches loaded script names, YAML paths and values. |
| `/ss refs <script> [page]` | Shows recognized direct skill calls and known callers. |
| `/ss profile start [script\|*] [seconds]` | Starts a bounded dispatch profile, defaulting to all scripts for 60 seconds. |
| `/ss profile show [page]` | Shows counts, errors and total/average/maximum dispatch times. |
| `/ss profile stop` | Stops collection and shows the report. |
| `/ss profile clear` | Stops collection and removes the report. |
| `/ss snapshot next <script\|mythic:SkillName> [player\|uuid\|*] [ticks]` | Observes the next matching cast and writes a state log. |
| `/ss snapshot run <script\|mythic:SkillName> [player] [ticks]` | Casts the real skill and records exposed state. |
| `/ss snapshot status` | Shows the capture state or saved log path. |
| `/ss snapshot stop` | Finishes the capture and saves a partial log. |

These commands require **StarScript Premium**. See [Development Tools](Development-Tools)
for examples, reference coverage and profiling limits, and [Skill Snapshots](Skill-Snapshots)
for pre-trigger, trigger and next-tick state logs. Manual validation, tracing, testing,
listing, information and reload commands remain available in both editions.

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
