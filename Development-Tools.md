# Development Tools

**Requires StarScript Premium.** These tools help you start a script, find the definition
you need, check direct skill calls, and measure busy scripts. All commands use `/ss`
(or `/starscript`) and require `starscript.admin`, which operators have by default.

| Tool | Command | What it does |
|------|---------|--------------|
| Starter files | `/ss create <template> <ScriptName>` | Writes a small, editable YAML example. |
| Find definitions | `/ss find <text...>` | Searches names, YAML paths and values in loaded scripts. |
| Skill references | `/ss refs <script> [page]` | Shows direct calls made by a script and known callers. |
| Script profiler | `/ss profile start [script\|*] [seconds]` | Collects execution counts and dispatch timings. |
| [Skill snapshots](Skill-Snapshots) | `/ss snapshot <next\|run\|status\|stop>` | Saves variables, condition results and exposed effect state for a cast to a JSON log. |

These tools use the StarScript Premium edition check. `Extensions.Enabled` does not
control them. The existing `/ss validate`, `/ss trace`, `/ss test`, `/ss info` and manual
reload commands remain available in both editions.

## Create a starter file

```text
/ss create event WelcomeMessage
/ss create command SayHello
/ss create function GreetingText
```

Choose one of three templates:

- `event`: sends a message to the joining player with `@self ~onJoin`.
- `command`: registers a player command with a text argument and a permission. For
  `SayHello`, the command is `/sayhello` and the permission is `starscript.examples.sayhello`.
- `function`: accepts a text input named `value` and returns it using `sendresult`.

Files are created directly in `plugins/StarScript/scripts/`, using the script name as
the filename. For example, the event command creates `scripts/WelcomeMessage.yml`:

```yaml
WelcomeMessage:
  Skills:
  - 'message{m="<green>Hello from WelcomeMessage!"} @self ~onJoin'
```

Use a name beginning with a letter, followed by letters, numbers or underscores, up
to 64 characters. Paths and reserved Windows device names are not accepted. The command
refuses to overwrite an existing file or reuse the name of a loaded script.

Edit the example, run `/ss validate`, then `/ss reload` when it is ready. If
[automatic reloading](Auto-Reload) watches the scripts folder, it can load the file
as soon as it is created. Generating a file does not itself run its skills.

The generated files use ordinary StarScript YAML. They can also run on Free unless
you add Premium features to them.

## Find a definition

```text
/ss find openstarmenu
/ss find param-value
/ss find Welcome to the server
```

Search is case-insensitive and treats all text after `find` as one literal query.
Each result shows the source file, the script's YAML path, and the matching value.
For example, `WelcomeMessage.Skills[1]` identifies the first entry in that script's
`Skills:` list. These are YAML paths, not physical line numbers.

Search includes scripts loaded from StarScript's folder and MythicMobs packs. It reads
the current loaded definitions, so comments, files that failed to load, and edits made
since the last reload are not searchable. Up to 20 matches are shown; use more specific
text to narrow a large result set. Long values are shortened in chat.

## Check direct skill references

```text
/ss refs GreetingText
/ss refs GreetingText 2
```

The report lists calls made by the selected script, followed by loaded scripts that
directly call it. Each entry includes its source file and YAML path. Results use pages
of 10 entries.

Recognized calls are `skill`, `metaskill`, `skillresult` (including `callfunction` and
`functioncall`), and `collection`'s `skill=` callback. The report scans `Skills:` lists
and menu icon click skills in loaded StarScript definitions.

Calls using placeholders or variables are marked **dynamic** in the outgoing list.
Their destinations cannot be established from YAML alone, so they are not counted as
known incoming calls. Inline skill lists, other callback fields, `randomskill`, extension
code, and calls from native MythicMobs mob/skill files are not followed. A report with
no known callers does not prove that a script is unused.

If a script collided with a native MythicMobs skill, the report shows its registered
name, such as `starscript_GreetingText`. Incoming calls are matched against that name
so calls to the unrelated native skill are not attributed to your script.

## Profile script execution

Start a 60-second profile of all StarScript skills:

```text
/ss profile start
```

Or choose one script and a duration:

```text
/ss profile start WelcomeMessage 30
/ss profile start * 120
```

Durations are whole seconds from 1 to 600. Profiling observes normal execution; it
does not run scripts for you. Trigger the event, use the script command, or use the
existing `/ss test` command if you want to execute a script deliberately.

```text
/ss profile show
/ss profile show 2
/ss profile stop
/ss profile clear
```

`show` reads the current results without stopping collection. `stop` freezes the
report, and `clear` stops collection and removes it. Starting a new profile after
the old one stops replaces the previous report. Only one profile runs at a time,
shared by all administrators.

Results are sorted by total time and show:

| Column | Meaning |
|--------|---------|
| Registered skill | The name MythicMobs uses for the StarScript skill. Trigger groups contribute to the same script. |
| Calls | Dispatch attempts that passed preliminary checks and finished while profiling was active. |
| Errors | Exceptions that escaped that execution. Errors handled or logged internally may not appear here. |
| Total ms | Sum of measured dispatch time. |
| Average ms | Total time divided by calls. |
| Max ms | Longest measured call. |

Timings cover the immediate call to the skill body, after typed input binding. They
exclude trigger selection, caster setup and preliminary condition/cooldown checks.
Calls rejected by those preliminary checks are not counted. Cancellation or failure
later during MythicMobs dispatch can still produce a sample; a call count does not
prove that its mechanics affected a target. StarScript events, commands and manual
tests are covered, along with calls through MythicMobs' `executeIfUsable` path, such
as `skill` and `skillresult`. Native MythicMobs skills do not receive their own rows.
Unchecked calls directly to `Skill.execute`, including some native callbacks and
third-party API calls, do not receive separate samples.

Time is **inclusive**: a caller includes time spent in nested skills, while nested
StarScript skills can also have their own rows. Do not add rows together as a measure
of server CPU usage. Delays and work scheduled after the call returns are outside that
sample. These measurements help find expensive dispatches; they do not measure the
complete lifetime of a delayed skill.

Profiling stops when its duration ends or scripts reload, including automatic and
MythicMobs-triggered script reloads. The last report remains available until cleared,
replaced or the plugin stops. Calls still running when collection stops are omitted.
Reports retain at most 2,048 distinct script names and count omitted samples if that
limit is reached.

## See also

- [Commands](Skills-Commands): validation, tracing and manual execution.
- [Skill Snapshots](Skill-Snapshots): capture a StarScript or MythicMobs skill before and during execution.
- [Automatic Reloading](Auto-Reload): watch YAML changes during development.
- [Free and Premium](Free-and-Premium): edition requirements.
