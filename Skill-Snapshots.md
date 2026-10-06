# Skill Snapshots

**Requires StarScript Premium and `starscript.admin`.** A snapshot records one observed
StarScript or MythicMobs skill cast to a JSON log. Use it to compare variables, targets,
condition results and exposed entity state before and during execution.

## Observe a normal cast

```text
/ss snapshot next WelcomeMessage Alex
/ss snapshot next mythic:FireBurst * 100
/ss snapshot status
```

`next` waits for a matching cast. It does not execute the skill. Trigger the event,
use the script's command, or let the mob cast its skill normally. This preserves the
real trigger, targets, typed inputs and event variables.

```text
/ss snapshot next <script|mythic:SkillName> [player|uuid|*] [ticks]
```

Use a StarScript name, or `mythic:` followed by a registered MythicMobs skill name.
Plain names prefer a loaded StarScript and otherwise look in MythicMobs' registry.
The prefix is useful when both have the same name. StarScript trigger groups share
their script's registered name, so the next observed group can start the capture.

The caster filter accepts an online player name, an entity UUID, or `*` for any caster.
It filters the **caster**, not the trigger or target. A player sender defaults to their
own UUID; console defaults to any caster. For a mob, use its UUID or `*`.

The optional duration is 1 to 1,200 server ticks, defaulting to 20. Supply the caster
argument before the duration. At normal server speed, 100 ticks is five seconds.
Increase it when the skill has delays, auras or callbacks you want to observe.
The final sample is scheduled one tick after that window to include work due on its
last tick where the execution path preserves the capture metadata.

## Cast a skill explicitly

```text
/ss snapshot run WelcomeMessage Alex
/ss snapshot run mythic:FireBurst Alex 100
```

```text
/ss snapshot run <script|mythic:SkillName> [player] [ticks]
```

`run` executes the real skill, including its effects. It uses the same caster setup
as `/ss test`: the chosen player is caster, trigger and initial entity target. Without
a player, a player sender uses themselves; console uses a virtual caster at the first
world's spawn. An explicitly named player must be online.

This runs the full skill with the API cause. It does not recreate a Bukkit event or
supply custom command arguments. For event-specific variables, typed function inputs,
or an actual mob caster, use `next` and reproduce the normal cast.

## Read or stop the capture

```text
/ss snapshot status
/ss snapshot stop
```

There is one capture at a time, shared by administrators. `status` shows whether it is
armed, recording, writing, saved, or failed to save, with the destination path.
`stop` ends it early and writes the partial report. A new capture is refused while
another is active or its file is still being written.

Logs are written to:

```text
plugins/StarScript/debug/snapshots/snapshot-<time>-<id>.json
```

The console reports the completed write. Each capture gets a new file; previous logs
are not overwritten or automatically deleted. Files contain actual exposed variable
values and player/entity identities, so review them before sharing them.

An armed capture expires after 120 seconds by default and writes an `ARM_TIMEOUT`
report if no matching hook was observed. Script reloads, including automatic and
MythicMobs-triggered reloads, finish the capture with `SCRIPTS_RELOADED`. Plugin shutdown
also writes a partial report. Temporary observation hooks on a native Mythic skill
are removed when capture ends. Stopping capture does not cancel the skill itself.

## Checkpoints and results

The JSON has a `header`, ordered `records`, and a `summary`. The header identifies
the selected skill, caster filter, duration and loaded definition. Each record has
a stage, elapsed milliseconds, a detail label and a state snapshot.

| Stage | Meaning |
|-------|---------|
| `PRE_TRIGGER` | Earliest available observation for the matching cast. StarScript dispatch captures before usability checks. Native skills may first be observed at a condition check or skill-start event. |
| `DISPATCH`, `SKILL_CHECK`, `SKILL_EXECUTE` | StarScript dispatch or typed-skill execution checkpoints. |
| `CONDITION_BEFORE` | About to run a real condition check, with its source and scope. |
| `CONDITION PASS`, `CONDITION FAIL`, `CONDITION ERROR` | Result of that evaluation, or an exception. These are the condition evaluator's returned results, including its configured action semantics. |
| `TRIGGER` | MythicMobs skill-start event, before the mechanic queue. |
| `TRIGGER_RESULT` | Cancellation state at the event's monitor phase. |
| `MECHANIC_CHECK`, `LINE READY`, `LINE SKIPPED` | A mechanic's usability check and result. |
| `MECHANIC_BEFORE`, `LINE DISPATCHED`, `LINE NOT DISPATCHED` | State before the mechanic and after its dispatch call returns. |
| `TARGETS` | MythicMobs' target event, including exposed entity/location targets. |
| `DISPATCH_READY`, `DISPATCH_BLOCKED`, `DISPATCH_RETURN`, `DISPATCH_ERROR` | StarScript's explicit dispatch result. A blocked dispatch did not run the skill body. |
| `POST_TRIGGER` | One server tick after capture starts. This sample also exists for an observed attempt blocked before the skill-start event. |
| `CAPTURE_END` | Final sample when the window ends, an administrator stops it, or scripts reload. |

Function, collection and other existing trace outcomes can also appear. Labels such as
`Skills[2]` and `Conditions[1]` identify entries in the observed definition, not physical
file line numbers. For a trigger group, skill-line indices refer to that group's lines.

Conditions are observed **once during normal execution**. Snapshots do not run a second
check or evaluate placeholders to fill in missing results. An unreported condition has
the header's default state `NOT_OBSERVED`; it is not assumed to pass. Short-circuiting,
cooldowns, cancellation, unloaded providers and unsupported internal checks can prevent
an evaluation. Native Mythic casts rejected before any available hook, including some
cooldown/chance checks, can leave a capture armed until another observed cast or timeout.

## What state is included

- Cause, power, async flag, termination/cancellation flags, supplied parameters and
  the caster's global cooldown ticks.
- Exposed skill, caster, trigger, target, world and global variable registries, including
  variable types, expiry state and values where available.
- Caster, trigger and target UUIDs, types, names, locations, velocity, health, absorption,
  fire ticks, validity and active potion effects where applicable.
- Exposed caster aura names and counts, plus entity and location targets.
- Bounded copies of lists, maps, arrays and common entity/item references.

Compare the same variable or entity across records to see how it changed. Values are
copied at the checkpoint, so later mutation does not rewrite earlier records. Maps use
an `entries` array of key/value pairs; collections use `values`. Unknown Java objects
are marked `OPAQUE`, unavailable getters are marked `unavailable`, and cycles/depth or
size limits produce truncation or omission markers.

## Timing and coverage limits

MythicMobs does not provide a universal skill-completion event. `POST_TRIGGER` is a
next-tick observation, **not confirmation that a delayed skill finished**. The capture
window follows observed work carrying the selected cast's metadata. Delayed/nested
branches that share that metadata can contribute records; independent casts do not.
Fresh metadata created by another plugin may lose that association.

StarScript skills have detailed line and condition hooks. A selected native Mythic
skill receives temporary hooks for its main mechanic queue and exposed condition lists.
Nested native skills expose their skill-start events, but their internal lines are not
automatically instrumented. Native delay, wait and cancel mechanics keep their own
queue handling and may lack individual line checkpoints. Targeter-internal filters,
third-party internals and individual target results are not exhaustively observed.

A dispatched mechanic may schedule later work. Its return does not prove that every
target changed, a client rendered particles, or an external operation succeeded. The
log reports available server state, not every internal effect or database value.
Off-thread checkpoints omit entity and scoped state rather than reading Bukkit entities
from another thread. Getter errors are recorded as unavailable state.
Snapshot collection adds work to the observed cast. Collect normal performance timings
without a snapshot running if you are using the profiler to compare script costs.

## Configuration

Add or edit this section in StarScript's `config.yml`, then restart:

```yaml
DevelopmentSnapshots:
  CaptureTicks: 20
  ArmTimeoutSeconds: 120
  MaxRecords: 300
  MaxBytes: 4194304
  MaxVariables: 256
  MaxTargets: 16
  MaxValueEntries: 64
  MaxValueDepth: 4
  MaxStringLength: 2048
```

Capture is always explicit; these settings do not start a capture. The feature requires
the StarScript Premium edition and is independent of `Extensions.Enabled` and `Debug`.

| Setting | Allowed range | Applies to |
|---------|---------------|------------|
| `CaptureTicks` | 1–1,200 | Default capture window. |
| `ArmTimeoutSeconds` | 1–600 | How long to wait for an observed cast. |
| `MaxRecords` | 10–5,000 | Checkpoints per log. |
| `MaxBytes` | 16,384–67,108,864 | Serialized checkpoint bytes; the header and summary add overhead. |
| `MaxVariables` | 1–4,096 | Variables per exposed registry. |
| `MaxTargets` | 1–256 | Entity targets per checkpoint. |
| `MaxValueEntries` | 1–1,024 | Entries per nested map, list or array. |
| `MaxValueDepth` | 1–12 | Nested value depth. |
| `MaxStringLength` | 64–32,768 | Characters per copied string. |

Out-of-range settings are clamped. A checkpoint also has a fixed traversal budget of
8,192 value nodes and 262,144 copied text characters to keep broad nested values bounded.
Once the log fills, further checkpoints are counted in `summary.omittedRecords`.
Limits can omit pre/post stages from a very busy capture, so always check that summary.

## See also

- [Live Debugging](Live-Debug): follow skill calls and resolved values in Studio.
- [Development Tools](Development-Tools)
- [Commands and basic tracing](Skills-Commands)
- [Automatic Reloading](Auto-Reload)
- [Free and Premium](Free-and-Premium)
