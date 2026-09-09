## Description
Fires on every line written to the server console/log. Not a Bukkit event, StarScript hooks
Log4j2's root logger directly, so this sees output from every plugin, not just its own.

**Disabled by default.** Set `ConsoleMessageTrigger.Enabled: true` in `config.yml` before using
`~onConsoleMessage`; a script using it while disabled logs a warning on load and the binding is
skipped. Off by default deliberately: this is the one trigger with a broader blast radius than
any other, since it affects every plugin's log output, not just StarScript's own events.

Universal `cancel=true` suppresses the log line itself (it never reaches the console/log file at
all), decided synchronously, purely from `contains=`/`regex=`, before any script actually runs.
A script's `Conditions:`/`Skills:` always run afterward on the main thread; nothing a script does
can retroactively suppress or restore that line. Use `cancel=true` on the trigger, rather than
`cancelevent` inside its skills. The filter decides on the thread that logs the message, which
can be the main thread or a worker thread; the skill actions still run on the main thread.

A single shared filter checks every bound `~onConsoleMessage` script once per log line, not one
filter per script.


## Config
| Attribute | Description                                                                  | Default |
|-----------|-------------------------------------------------------------------------------------|---------|
| contains  | Only fire when the line contains this exact substring                               | (any) |
| regex     | Only fire when the line matches this regex (`.find()`, not a full-line match)         | (any) |

A binding with neither `contains=` nor `regex=` set matches every single line: every plugin's
every log message, all the time. Combine with `cancel=true` carefully: cancelling too broad a
filter can silently swallow console output you still needed to see.


## Skill Variables
| Variable | Description |
|----------|-------------|
| event-message | The raw log line's text |


## Examples
```yaml
# Silences a specific noisy warning from another plugin, without touching StarScript's own config.
SilenceNoisyWarning:
  Events:
  - '~onConsoleMessage{contains="[SomePlugin] Deprecated API usage";cancel=true}'
  Skills: []
```

```yaml
# Pages an admin (via a bridged Discord webhook mechanic, or similar) whenever an exception
# appears in the console from ANY plugin.
WatchForExceptions:
  Skills:
  - broadcast{m="<red>Exception detected in console - check logs!"} @onlineplayers ~onConsoleMessage{regex="Exception|Error"}
```


## See Also
- [Triggers](Skills-Triggers): the full trigger catalog.
