# Development Tools

**Requires StarScript Premium.** These tools help you start a script, find the definition
you need, check direct skill calls, and measure busy scripts. All commands use `/ss`
(or `/starscript`) and require `starscript.admin`, which operators have by default.

| Tool | Command | What it does |
|------|---------|--------------|
| Starter files | `/ss create <template> <ScriptName>` | Writes a small, editable YAML example. |
| Find definitions | `/ss find <text...>` | Searches names, YAML paths and values in loaded scripts. |
| Skill references | `/ss refs <script> [page]` | Shows direct calls made by a script and known callers. |
| [Script profiler](Script-Profiler) | `/ss profile start [script\|*] [seconds]` | Collects aggregate/per-script execution and component timings. |
| [Studio editor](Web-Editor) | `/ss editor` | Opens a private, one-use browser login for editing with suggestions and local draft recovery. |
| [Live debugging](Live-Debug) | Studio's **Live debug** view | Follows observed skill calls and optionally captures resolved placeholder and variable values. |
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

Durations are whole seconds from 1 to `Profiler.MaxSeconds` (600 by default). Profiling observes normal execution; it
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

Results are sorted by active time and show:

| Column | Meaning |
|--------|---------|
| Registered skill | The name MythicMobs uses for the StarScript skill. Trigger groups contribute to the same script. |
| Calls | Completed measured dispatch attempts. |
| Errors | Exceptions that escaped that execution. Errors handled or logged internally may not appear here. |
| Active ms | Time attributed to this script and its observed components, excluding nested scripts' own time. |
| Dispatch average ms | Inclusive dispatch total divided by calls. |
| Max ms | Longest measured call. |
| p95 ms | Upper histogram bound for the 95th percentile of dispatch durations. |

The command also shows aggregate main/async execution and the five hottest measured
components by self time. The [Studio panel](Web-Editor) adds script tables, component
hotspots, expandable call trees, flame graphs and sampled Java stacks.

Aggregate active time counts observed nested work once. Dispatch totals remain inclusive,
and neither is a server CPU percentage. Delayed wrapped mechanics still contribute to
their owning script's active time; scheduled waiting is excluded. Native scheduling-sensitive
mechanics keep their original types. Some callbacks and independently scheduled work may
not be measured. Read [Script Profiler](Script-Profiler) for exact coverage, interpretation,
configuration limits and export behavior.

Captures stop on timeout or script reload. Unfinished scopes and samples beyond configured
limits are omitted and reported. No capture starts automatically when the plugin enables.

## See also

- [Commands](Skills-Commands): validation, tracing and manual execution.
- [Web Editor](Web-Editor): create and edit YAML in a browser, then reload explicitly.
- [Script Profiler](Script-Profiler): measurements, views and capture limits.
- [Skill Snapshots](Skill-Snapshots): capture a StarScript or MythicMobs skill before and during execution.
- [Automatic Reloading](Auto-Reload): watch YAML changes during development.
- [Free and Premium](Free-and-Premium): edition requirements.
