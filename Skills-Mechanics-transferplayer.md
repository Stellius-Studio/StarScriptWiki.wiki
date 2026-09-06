## Description
Sends a targeted online player a native Minecraft transfer request for a hostname
or IP address and port. The client connects to that destination directly.

Use this for a destination address. For a backend's logical name on a BungeeCord
or Velocity proxy, use [`connect`](Skills-Mechanics-connect).

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| host | address | Destination hostname or IP address, without a URL scheme or path. Supply the port separately. Supports placeholders. | none (required) |
| port | | Destination port, from `1` to `65535`. Supports placeholders. | `25565` |

## Examples

```yaml
VisitBuildServer:
  Skills:
  - transferplayer{host=build.example.org;port=25565} @trigger

VisitEventServer:
  Skills:
  - transferplayer{host=events.example.org;port=25570} @trigger
```

## Notes

- Native transfers require a compatible client; Minecraft introduced them in 1.20.5.
  The destination must accept transfers. On Paper 1.21.11, enable
  `accepts-transfers=true` in the destination's `server.properties`.
- A successful skill result means the transfer request was sent. It does not confirm
  that the player reached the destination or passed its login checks.
- The existing `transfer` alias still belongs to [`connect`](Skills-Mechanics-connect).

## Aliases

- [x] connecthost

## See Also

- [`connect`](Skills-Mechanics-connect)
- [Paper player transfer API](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Player.html#transfer(java.lang.String,int))
