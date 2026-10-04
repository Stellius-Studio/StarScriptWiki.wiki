## Description
Fires before entering the world. On Paper, this is the connection's initial configuration
(`PlayerConnectionInitialConfigureEvent`), before a Bukkit player entity exists. On Spigot,
it uses the later `PlayerLoginEvent` stage.

StarScript exposes a non-entity context on both platforms, even though Spigot's login event
already has a player. Use the identity variables below for connection-time work. Actions
requiring a player, such as inventory changes, `@self`/`@trigger` player targeting or messages
to that player, belong in `~onJoin` or `~onPlayerReady`. Adding a delay does not turn this
captured context into a player context.

The event itself occurs before joining; async event dispatch or an explicit delay schedules
skill execution on the main thread. This trigger is not a synchronous login admission gate.
Refreshing biome registries does not fire this initial-configuration trigger again.

On Paper, StarScript does not register the legacy login listener, so this trigger does not
block client reconfiguration. Spigot has no live reconfiguration path and requires a reconnect
for changed biome visual profiles. See [Paper and Spigot](Paper-and-Spigot#trigger-differences).

## Config

None.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-hostname` | Hostname used to connect, or empty when unknown |
| `event-name` | Connecting profile's name |
| `event-uuid` | Connecting profile's UUID as text |
| `event-address` | Client address supplied by the connection/login event |
| `event-transferred` | Whether the connection was transferred from another server |

## Examples

Log the connecting profile before the player enters the world:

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
