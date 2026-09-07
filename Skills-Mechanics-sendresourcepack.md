## Description
Use `sendstarresourcepack` to select StarScript's implementation. `sendresourcepack`
remains an alias for versions without a built-in mechanic of that name. MythicMobs 5.12.1
has its own `sendresourcepack`, which takes precedence and uses different hash handling.

Sends a resource pack to a player by URL/hash, via [PacketEvents](https://github.com/retrooper/packetevents)
directly rather than Bukkit's own `Player#setResourcePack`. `id=` gives the pack its own identity
so it can later be removed independently of any other pack sent to the same player, without
replacing them; see [removeresourcepack](Skills-Mechanics-removeresourcepack).

Multi-pack stacking (each sent pack keeping its own removable identity, rather than the last one
sent replacing every previous one) is a Minecraft 1.20.3+ protocol feature. `id=` is silently
ignored on older clients: the pack still sends, it just can't be individually removed later on
that old a client (removing without an `id=` still works, clearing whatever pack it has).

Requires the PacketEvents plugin installed alongside StarScript (soft dependency); see
[Requirements](Skills-Triggers-resourcePackResponse#requirements). Use
[resourcePackResponse](Skills-Triggers-resourcePackResponse) to react to whether the player
accepted/declined/loaded it.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| url       |         | The pack's download URL. Required.                 | none (required) |
| hash      |         | The pack's SHA-1 hash (40 hex chars). Recommended so the client can skip re-downloading an already-cached pack. | (none) |
| id        |         | This pack's identity, for later independent removal. Any string, internally hashed into a UUID, so the same `id=` always refers to the same pack. | (random, unremovable individually) |
| required  |         | If `true`, the client is kicked if it declines/fails to load the pack. | `false` |
| message / m |       | Custom prompt message shown with the pack request. MiniMessage formatting supported. | (client's default prompt) |


## Examples
```yaml
SendCosmeticsPack:
  Skills:
  - sendstarresourcepack{url=https://example.com/cosmetics.zip;id=cosmetics;message="<yellow>Optional cosmetics pack"} @self
```

```yaml
# required=true - declining kicks the player, so make the message clear about that.
SendRequiredPack:
  Skills:
  - sendstarresourcepack{url=https://example.com/required.zip;id=core;required=true;message="<red>This pack is required to play."} @self
```


## See Also
- [removeresourcepack](Skills-Mechanics-removeresourcepack): removes a pack sent by this mechanic, by its `id=`.
- [resourcePackResponse](Skills-Triggers-resourcePackResponse): reacts to accept/decline/load status, with the pack id.
- [resourcePack](Skills-Triggers-resourcePack): the older single-pack Bukkit-event trigger.
