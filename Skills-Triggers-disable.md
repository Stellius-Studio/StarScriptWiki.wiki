## Description
Fires once when StarScript is disabled — a normal server shutdown, a full `/reload`, or the
plugin being disabled directly. This is not a Bukkit event; it's driven by StarScript's own
scheduler, from the plugin's `onDisable()`.

It runs **synchronously on the main thread, before any script unbinds**, so bindings can still
do final world writes, saves, or cleanup while every mechanic is live. The server is waiting on
it — keep the work short. There is no real player caster; it uses a virtual caster anchored at
the first world's spawn location.

A hard crash, a `kill -9`, or a power loss never reaches `onDisable()`, so this does **not** fire
in those cases. For cleanup that must also survive a crash, pair it with an
[`~onServerStart`](Skills-Triggers-serverStart) check plus persistent
[storage](Skills-Mechanics-setstorage) (StarScript / MythicMobs global variables are only saved
to disk on an orderly shutdown, so they are gone after a crash).


## Config
None.


## Skill Variables
None.


## Examples
```yaml
# Announce the shutdown and flush a running event's score to storage.
Skills:
- broadcast{m="<gray>Server restarting — see you soon."} @onlineplayers ~onDisable
- setstorage{key=event_score;value=<global.var.event-score>;scope=global} @self ~onDisable
```

```yaml
# Remove a temporary structure a script built, so it isn't left in the world.
Skills:
- skill{s=TearDownArena} @Server ~onDisable ?variableIsSet{var=global.arena-anchor}
```


## Notes
- Fires on `/reload` and `/reload confirm` too (those disable every plugin). It does **not** fire
  on `/starscript reload`, which only re-reads script files without disabling the plugin.
- Not repeatable — a plugin disables once per server run.
- Async mechanics and `delay` don't work here: the scheduler stops right after `onDisable()`
  returns, so anything deferred never executes. Use direct, synchronous mechanics only.


## See Also
- [serverStart](Skills-Triggers-serverStart) — the startup counterpart, for one-time setup and
  post-crash cleanup.
- [timer](Skills-Triggers-timer) — the other scheduled (non-Bukkit-event) trigger, for repeating fires.
