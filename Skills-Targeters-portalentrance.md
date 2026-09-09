## Description

`@portalEntrance` returns the source location of the player's most recently recorded portal
teleport. It supports vanilla Nether portals, End portals and End gateways, plus local
CelestialPortals travel. [portalExit](Skills-Targeters-portalexit) returns the destination.

Locations are saved in player data and remain available after travel, reconnects and server
restarts. Cancelled teleports and ordinary plugin teleports do not replace portal history.
History starts when this feature is installed.

Vanilla `~onPortal` fires while searching for a destination. History updates at the final,
uncancelled teleport event, after destination edits; an inline query during the earlier
portal event can still return the previous trip. CelestialPortals' destination event is
correlated with its subsequent local teleport, including its centered landing position.

[`~onPortal`](Skills-Triggers-portal) also supports CelestialPortals local travel and outgoing
server transfers. Use `source=CELESTIALPORTALS` to restrict that trigger to this provider.

Cross-server CelestialPortals transfers do not expose a resolved local destination in that
event and are not recorded as a local trip. History is stored separately on each server.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `player` | Player name or UUID; accepts Mythic placeholders. | Inherited player targets, then player caster, then player trigger. |
| `world` | Loaded world name or UUID; accepts placeholders. Retrieves the last entrance recorded in this world. | Latest entrance across all worlds. |

Names resolve online players or server-cached profiles; UUIDs support saved offline history.
Explicit unknown or blank player/world values, missing history and unavailable worlds return
no location. Per-world entrance and exit histories are independent and may refer to different
trips when filtered by different worlds.

## Examples

```yaml
ShowLastEntrance:
  Skills:
  - effect:particles{p=portal;amount=10} @portalEntrance

ShowWorldEntrance:
  Skills:
  - effect:particles{p=portal;amount=10} @portalEntrance{player=finder17;world=world}
```

## See also

- [Portal exit](Skills-Targeters-portalexit)
- [Targeters](Skills-Targeters)
