## Description

`@portalExit` returns the final destination of the player's most recently recorded portal
teleport. It supports vanilla Nether portals, End portals and End gateways, plus local
CelestialPortals travel. Destination changes made before the final teleport event's monitor
phase are included. Cancelled teleports leave the previous history intact.

History persists across reconnects and restarts. See [portalEntrance](Skills-Targeters-portalentrance)
for event timing, local CelestialPortals support and cross-server limitations.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `player` | Player name or UUID; accepts Mythic placeholders. | Inherited player targets, then player caster, then player trigger. |
| `world` | Loaded world name or UUID; accepts placeholders. Retrieves the last exit recorded in this world. | Latest exit across all worlds. |

Names resolve online players or server-cached profiles; UUIDs support saved offline history.
Explicit unknown or blank player/world values, missing history and unavailable worlds return
no location. The world refers to the destination, not the entrance.

## Examples

```yaml
ShowLastExit:
  Skills:
  - effect:particles{p=portal;amount=10} @portalExit

ShowNetherExit:
  Skills:
  - effect:particles{p=portal;amount=10} @portalExit{player=finder17;world=world_nether}
```

## See also

- [Portal entrance](Skills-Targeters-portalentrance)
- [Targeters](Skills-Targeters)
