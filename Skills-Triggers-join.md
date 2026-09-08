## Description
Fires when a player joins the server (`PlayerJoinEvent`), while their connection/client is still
settling in. A `message{...}` (or similar) line on `~onJoin` with no delay can fire correctly but
never actually show up for the player. Add `delay=20` (1 second) to give the client a moment, or
use `ready=true` (below) to wait for its real "finished loading" signal instead of guessing a tick
count; see [Universal trigger token options](Skills-Scripts#universal-trigger-token-options).

`~onFirstJoin` is a standalone alias for `~onJoin{firstjoin=true}` - same event, same
`event-message` variable, just a dedicated trigger name so a first-time-welcome script doesn't
need the config flag at all.

Paper reconfiguration, including [refreshbiomeprofiles](Skills-Mechanics-refreshbiomeprofiles),
can cause a new join event without the player disconnecting. Do not start a registry refresh
unconditionally from a join script. For initial connection work using identity variables only,
use [~onConnect](Skills-Triggers-connect).


## Config
| Attribute | Description                                              | Default |
|-----------|--------------------------------------------------------------|---------|
| firstjoin | Only fire if this is the player's first ever join on the server (`~onFirstJoin` always behaves as if this is `true`) | false   |
| ready     | Requires PacketEvents. Waits for the client's "finished loading" packet instead of `delay=`; falls back to `delay=`/immediate if PacketEvents isn't installed. Overrides `delay=` when set. | false   |


## Skill Variables
| Variable        | Description                              |
|-------------------|-----------------------------------------------|
| `event-message`    | The join message text, empty if none            |


## Examples
```yaml
Skills:
- message{m="<green>Welcome back, <trigger.name>!"} @self ~onJoin{delay=20}
```

```yaml
Skills:
- message{m="<gold>Welcome to the server, <trigger.name>! Type /help to get started."} @self ~onJoin{firstjoin=true;delay=20}
```

```yaml
# Same as above, via the dedicated alias and ready=true instead of firstjoin=/delay=.
Skills:
- message{m="<gold>Welcome to the server, <trigger.name>! Type /help to get started."} @self ~onFirstJoin{ready=true}
```


## See Also
- [quit](Skills-Triggers-quit): the logout equivalent.
- [`~onPlayerReady`](Skills-Triggers-playerReady): a dedicated standalone trigger for the same "finished loading" signal, for scripts that don't otherwise need `~onJoin`'s config/variables.
