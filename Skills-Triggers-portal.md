## Description
`~onPortal` fires for vanilla portal travel and CelestialPortals travel when that plugin is installed.

Vanilla uses `PlayerPortalEvent`, while the server is resolving the destination.
CelestialPortals uses its `PortalTeleportEvent` for a resolved local destination and
`CrossServerTeleportEvent` for an outgoing server transfer. Each route fires once; the
earlier CelestialPortals entry event does not also fire this trigger.


## Config
| Attribute | Description                                                     | Default |
|-----------|------------------------------------------------------------------------|---------|
| cause     | Vanilla teleport cause, such as `NETHER_PORTAL` or `END_PORTAL`, or `CELESTIAL_PORTAL` for CelestialPortals local/cross-server travel. | any |
| source    | `VANILLA` or `CELESTIALPORTALS`. Case-insensitive. | any |

Existing vanilla cause filters keep their meaning. An unfiltered `~onPortal` handles both providers.
The Progression category and per-trigger enable settings apply to both providers.

The usual trigger options apply. `cancel=true` cancels the underlying event immediately,
including a CelestialPortals server transfer. Use `sync=true` if skill mechanics such as
`cancelevent` need to run during the event. By default, skills run one tick later on the main thread.
CelestialPortals may still be loading destination chunks then, so this trigger is not a
guarantee that the player has arrived. Cancelling does not require destination chunks to load.


## Skill Variables
| Variable       | Description        |
|------------------|--------------------------|
| `event-cause`     | Vanilla teleport cause, or `CELESTIAL_PORTAL`. |
| `event-source`    | `VANILLA` or `CELESTIALPORTALS`. |
| `event-crossserver` | `true` for a CelestialPortals server transfer, otherwise `false`. |
| `event-from-world`, `event-from-x`, `event-from-y`, `event-from-z` | Source world name and coordinates. |
| `event-to-world`, `event-to-x`, `event-to-y`, `event-to-z` | Destination at trigger dispatch, when available. Absent for cross-server transfers. Later event listeners can still change a local destination. |
| `event-target-server` | Destination server name for cross-server transfers only. |
| `event-portal-type` | CelestialPortals type ID for cross-server transfers only. |


## Examples
```yaml
Skills:
- message{m="<red>The Nether awaits..."} @self ~onPortal{cause=NETHER_PORTAL}
```

```yaml
CelestialPortalNotice:
  Skills:
  - message{m="<gold>Travelling through a CelestialPortal."} @self ~onPortal{source=CELESTIALPORTALS}

BlockCelestialTravel:
  Skills:
  - message{m="<red>Portal travel is disabled."} @self ~onPortal{cause=CELESTIAL_PORTAL;cancel=true}
```

`@portalEntrance` and `@portalExit` keep the final local teleport history separately.
They can still hold the previous trip while this earlier trigger is running. Cross-server
trigger support does not add remote destination coordinates to those location targeters.


## See Also
- [teleport](Skills-Triggers-teleport): fires for any teleport, with origin/target locations.
- [portalEntrance](Skills-Targeters-portalentrance) and [portalExit](Skills-Targeters-portalexit): persistent local portal history.
