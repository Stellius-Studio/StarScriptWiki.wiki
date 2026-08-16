## Description
Fires when a watched database row or file changes — including changes made by something OTHER
than StarScript itself (e.g. another plugin writing directly into a shared table, or an external
process editing a file). Not a Bukkit event — like `~onTimer`, it's driven by StarScript's own
scheduler, and the actual detection work (querying the database, watching the filesystem) runs
off the main thread to minimize server impact.

Also fires a real MythicMobs `MythicTriggerEvent` (server-scoped) alongside running any bound
StarScript scripts, so other plugins/addons with their own `@EventHandler` on that event can
observe a detected change too — not just StarScript's own scripts. This does **not** make a
MythicMobs mob's own `Skills:` list react (a mob only casts its own skills when the trigger's
caster is that exact mob, which doesn't apply here — there's no mob involved in a database/file
change in the first place).

Two independent modes, chosen by which config field is set:

- **Database mode** (`table=`) — periodically polls a table (async, on `interval=`), diffing
  against the previous poll to detect created/updated/deleted rows.
- **File mode** (`file=`) — watches a single file via the OS's native file-change notifications
  (Java's `WatchService`), reacting almost immediately rather than polling on an interval.

`table=` and `file=` are mutually exclusive on one binding — set exactly one.


## Config — database mode
| Attribute | Description                                                                  | Default |
|-----------|-------------------------------------------------------------------------------------|---------|
| table     | The table to watch. **Required** for database mode.                                 | none |
| key       | Exact row key to watch. Exactly one of `key=`/`keypattern=` is required.             | none |
| keypattern | Regex — watches every row whose key matches.                                        | none |
| interval  | Ticks between each poll (20 ticks = 1 second). **Required** — the binding is silently skipped with a warning if missing or less than 1 | none |
| keycolumn | Column holding each row's key                                                        | `var_name` |
| valuecolumn | Column holding each row's value                                                    | `var_value` |
| ownercolumn | Column holding the owner scope. Set to an empty string for a table with no owner column. | `owner_uuid` |

Bindings that watch the same `(interval, table, keycolumn, valuecolumn, ownercolumn, key filter)`
combination share ONE underlying poll task, not one per script — same dedup pattern `~onTimer`
uses for shared `interval=` values, extended here to also dedupe on the poll target.

The first poll after a (re)load only establishes a baseline snapshot — it never fires, since
there's no prior value to diff against yet. Only changes detected on a SECOND poll onward fire.


## Config — file mode
| Attribute | Description                                                                  | Default |
|-----------|-------------------------------------------------------------------------------------|---------|
| file      | Path to the file to watch (relative to the server's working directory, or absolute). **Required** for file mode. | none |

File mode only signals THAT a file changed and how (created/modified/deleted) — it does not diff
file *contents*, so `event-old-value`/`event-new-value` are always empty for file-mode fires. If
you need the new content, read it yourself (e.g. [readyaml](Skills-Mechanics-readyaml)/
[readjson](Skills-Mechanics-readjson)) after the trigger fires.


## Skill Variables
| Variable | Description |
|----------|-------------|
| event-key | The changed row's key (database mode) or the file's path (file mode) |
| event-old-value | The previous value (database mode only; always empty in file mode) |
| event-new-value | The new value (database mode only; always empty in file mode) |
| event-change-type | `CREATED`, `UPDATED`, or `DELETED` |
| event-source | `DATABASE` or `FILE` |


## Examples
```yaml
# Reacts when another plugin (or an external process) writes into StarScript's own
# script_vars table for the "announcement" key, bypassing setsql entirely.
WatchAnnouncement:
  Skills:
  - broadcast{m="<gold>Announcement updated: <skill.var.event-new-value>"} @trigger ~onServerStorageUpdate{key=announcement;interval=100}
```

```yaml
# Watches every balance row in a custom 'economy' table, polled every second.
WatchEconomy:
  Skills:
  - consolemessage{m="<skill.var.event-key> balance changed: <skill.var.event-old-value> -> <skill.var.event-new-value>"} @trigger ~onServerStorageUpdate{table=economy;keypattern=.*;interval=20}
```

```yaml
# Reacts within moments of another process writing to a file StarScript doesn't own.
WatchExportFile:
  Skills:
  - consolemessage{m="export file <skill.var.event-change-type>"} @trigger ~onServerStorageUpdate{file=plugins/OtherPlugin/export.json}
```


## See Also
- [timer](Skills-Triggers-timer) — the other interval-driven scheduled trigger.
- [setsql](Skills-Mechanics-setsql) — see its Custom tables section for `table=`/`keycolumn=`/`valuecolumn=`/`ownercolumn=`, the same fields used here.
- [readyaml](Skills-Mechanics-readyaml) / [readjson](Skills-Mechanics-readjson) — read a changed file's actual content after a file-mode fire.
