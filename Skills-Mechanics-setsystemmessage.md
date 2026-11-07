## Description
Rewrites or hides the vanilla system message of the event the script is running inside: the
"joined the game" message on [`~onJoin`](Skills-Triggers-join)/`~onFirstJoin`, "left the game" on
`~onQuit`, and the death message on death triggers backed by a `PlayerDeathEvent`.

The change only lands if the script runs inline during the event, before the server broadcasts
the message. On a `delay=`ed, `ready=true` or otherwise deferred run the message is already out,
so the mechanic reports `CONDITION_FAILED` and changes nothing. Gate it behind a `?condition`
(permission, meta, ...) to get per-player variants.

Aliases `setjoinmsg`, `setquitmsg` and `setdeathmsg` pin the mechanic to the join, quit or death message, using the same
`message=`/`m=` syntax as MythicRPG's `setJoinMessage`/`SetQuitMessage`, so scripts written for
either read the same (`setdeathmsg` follows the same pattern). They are deliberately not named `setjoinmessage`/`setquitmessage`, which
MythicRPG owns. You can also pin with `type=`.


## Config
| Option | Aliases | Default | Description |
|--------|---------|---------|-------------|
| `message` | `m`, `msg`, `text` | none | The new message, MiniMessage. Placeholders resolve against the event's player. Required unless `hide=true`. |
| `hide` | `suppress` | `false` | Suppress the message entirely. |
| `type` | | any | `join`, `quit` or `death`. Only act when the running event is of that kind. |


## Examples
```yaml
# Players arriving from another server get a custom join message; admins join silently.
Skills:
- setsystemmessage{type=join;hide=true} @trigger ~onJoin -hasPermission{node=join.silent}
- setjoinmsg{m="<yellow><player.name> arrived from the hub"} @trigger ~onJoin -hasPermission{node=join.arrived}
```

```yaml
# Keep "left the game" for everyone except players with a custom departure line.
Skills:
- setquitmsg{m="<yellow><player.name> departed to another server"} @trigger ~onQuit -hasPermission{node=quit.departed}
```


## See Also
- [`~onJoin`](Skills-Triggers-join) / `~onQuit`: the triggers this mechanic runs inside.
- [`cancelblockbreak`](Skills-Mechanics-cancelblockbreak): the same live-event pattern for block breaks.
