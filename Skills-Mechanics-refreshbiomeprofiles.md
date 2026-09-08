## Description
Refreshes a player's biome visual profiles without disconnecting, using Paper's client
reconfiguration API and PacketEvents. It briefly removes the player from the world view,
resends their registry definitions, and returns them to the world.

```yaml
RefreshVisualProfiles:
  Skills:
  - refreshbiomeprofiles @trigger
```

Run `/ss reload` first to read edits to `biome-effects.yml`. This mechanic sends the currently
loaded profiles. It does not read the file itself. Switching between profiles already sent
to the player only needs [setplayerbiome](Skills-Mechanics-setplayerbiome).

This updates the separate client visual profiles. Changes to real profile biomes used by
[setbiome](Skills-Mechanics-setbiome) require a server restart before worlds load.

## Requirements and behavior

- PacketEvents 2.13.0 or a compatible newer version, on supported Paper 1.21.11 and 26.x servers.
- The client must use the same protocol version as the server.
- The player must have connected with the biome service enabled so the original registries were captured.
- Paper must allow the connection to reenter configuration. Legacy `PlayerLoginEvent` listeners
  in other plugins block this; the mechanic reports their plugin names in the server log.
- A connection that already used the legacy login path must reconnect once after the blocking
  listeners are removed. Modern `~onConnect` no longer registers that legacy event.

Registry names, original biome IDs and other registry definitions are preserved. Updated
visual profiles are rebuilt from the captured server biome definitions. If a profile cannot
be built, the refresh is rejected before the player leaves the game.

This is asynchronous. A successful skill result means the refresh was started. Wait for
`~onPlayerReady` before repainting chunks; subsequent lines in the same skill do not wait.
The world reload clears existing one-time biome illusions. Reapply the desired profile after
loading. Join/player-ready scripts may run again; do not start a refresh unconditionally from
a join/player-ready trigger. `~onConnect` is initial-configuration-only and is not fired by this refresh.

## Attributes

None. Targets players.

## See Also

- [Biome Visual Profiles: setup and online edits](Examples-BiomeProfiles)
- [setplayerbiome](Skills-Mechanics-setplayerbiome)
- [~onConnect](Skills-Triggers-connect)
