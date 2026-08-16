## Description
Sends a custom, multi-field plugin-messaging payload to another backend server through the
proxy — or to whatever server a named player is currently on — via BungeeCord/Velocity's
`bungeecord:main` channel's `Forward`/`ForwardToPlayer` envelope. Requires a BungeeCord or
Velocity proxy in front of the backend servers.

Unlike [connect](Skills-Mechanics-connect), this doesn't move any player — it relays a payload
that a plugin on the receiving server reads back out, the same mechanism plugins use to
communicate arbitrary data across servers via the proxy. The receiving server needs a plugin
listening on the same `channel=` name (via Bukkit's `Messenger.registerIncomingPluginChannel`)
that reads the `data1`..`data5` fields back out as UTF strings, in order.

Exactly one of `server=`/`player=` must be set — both or neither is an invalid config. The
sending script's caster must be an online player (used to carry the packet to the proxy); if
the caster isn't an online player, the mechanic fails.

`data1`..`data5` are optional and support placeholders. A gap is preserved rather than
compacted — if only `data1` and `data3` are set, `data2` is still sent as an empty string so
`data3` stays in its position on the receiving end.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| channel   |         | The custom channel name the receiving plugin listens on (e.g. `myplugin:sync`) | none (required) |
| server    |         | The name of the backend server to forward to (as registered on the proxy). Exactly one of `server=`/`player=` required. | none |
| player    |         | The name of a player to forward to, wherever they currently are. Exactly one of `server=`/`player=` required. | none |
| data1     |         | First payload field, sent as a UTF string          | none (omitted if unset) |
| data2     |         | Second payload field                               | none (omitted if unset) |
| data3     |         | Third payload field                                | none (omitted if unset) |
| data4     |         | Fourth payload field                               | none (omitted if unset) |
| data5     |         | Fifth payload field                                | none (omitted if unset) |


## Examples
```yaml
NotifyLobby:
  Skills:
  - sendpluginmessage{server=lobby;channel=myplugin:sync;data1=playerJoined;data2=<caster.name>} @trigger
```

```yaml
PingPlayer:
  Skills:
  - sendpluginmessage{player=Notch;channel=myplugin:sync;data1=ping} @trigger
```


## Aliases
- [x] sendplugin
- [x] spm


## See Also
- [connect](Skills-Mechanics-connect) — sends a player (not a message) to another server over the same proxy channel family.
