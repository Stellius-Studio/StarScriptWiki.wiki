## Description
Fires before entering the world, when Paper starts the connection's initial configuration
(`PlayerConnectionInitialConfigureEvent`). This uses the modern connection API and does not
register the legacy `PlayerLoginEvent` that disables client reconfiguration.

This stage has a connection and player profile, but no Bukkit player entity. Use the identity
variables below for connection-time work. Actions requiring a player, such as inventory changes,
`@self`/`@trigger` player targeting or messages to that player, belong in `~onJoin` or
`~onPlayerReady`. Adding a delay does not turn this captured context into a player context.

The event itself occurs before joining; async event dispatch or an explicit delay schedules
skill execution on the main thread. This trigger is not a synchronous login admission gate.
Refreshing biome registries does not fire this initial-configuration trigger again.

## Config

None.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-hostname` | Hostname used to connect, or empty when unknown |
| `event-name` | Connecting profile's name |
| `event-uuid` | Connecting profile's UUID as text |
| `event-address` | Client address supplied by Paper |
| `event-transferred` | Whether the connection was transferred from another server |

## Examples

Log the connecting profile before a player entity exists:

```yaml
ConnectionLog:
  Skills:
  - log{m="Connecting profile <skill.var.event-name> (<skill.var.event-uuid>)"} ~onConnect
```

Use player-ready timing for a welcome message or biome visual:

```yaml
WelcomePlayer:
  Skills:
  - message{m="<aqua>Welcome!"} @self ~onPlayerReady
  - setplayerbiome{profile=enchanted;radius=3} @self ~onPlayerReady
```

Existing `~onConnect` scripts that act on a player must move those lines to `~onJoin` or
`~onPlayerReady`. The trigger name and `event-hostname` variable remain available.
