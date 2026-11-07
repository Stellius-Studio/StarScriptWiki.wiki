## Description
Rewrites or hides the vanilla system message of the event the script is running inside: the
"joined the game" message on [`~onJoin`](Skills-Triggers-join)/`~onFirstJoin`, "left the game" on
`~onQuit`, and the death message on death triggers backed by a `PlayerDeathEvent`.

The change only lands if the script runs inline during the event, before the server broadcasts
the message. On a `delay=`ed, `ready=true` or otherwise deferred run the message is already out,
so the mechanic reports `CONDITION_FAILED` and changes nothing. Gate it behind a `?condition`
(permission, meta, ...) to get per-player variants.

Aliases `setjoinmessage`, `setquitmessage` and `setdeathmessage` pin `type=` so they can never
rewrite the wrong message.


## Config
| Option | Aliases | Default | Description |
|--------|---------|---------|-------------|
| `message` | `msg`, `text` | none | The new message, MiniMessage. Placeholders resolve against the event's player. Required unless `hide=true`. |
| `hide` | `suppress` | `false` | Suppress the message entirely. |
| `type` | | any | `join`, `quit` or `death`. Only act when the running event is of that kind. |


## Examples
```yaml
# Players arriving from another server get a custom join message; admins join silently.
Skills:
- setsystemmessage{type=join;hide=true} @trigger ~onJoin -hasPermission{node=join.silent}
- setjoinmessage{message="<yellow><player.name> arrived from the hub"} @trigger ~onJoin -hasPermission{node=join.arrived}
```

```yaml
# Keep "left the game" for everyone except players with a custom departure line.
Skills:
- setquitmessage{message="<yellow><player.name> departed to another server"} @trigger ~onQuit -hasPermission{node=quit.departed}
```


## See Also
- [`~onJoin`](Skills-Triggers-join) / `~onQuit`: the triggers this mechanic runs inside.
- [`cancelblockbreak`](Skills-Mechanics-cancelblockbreak): the same live-event pattern for block breaks.
