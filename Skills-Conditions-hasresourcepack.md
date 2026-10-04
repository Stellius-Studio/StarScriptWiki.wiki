## Description
True if the caster has a server resource pack applied.

Paper uses its native player state. Spigot tracks resource-pack acknowledgements for the
current connection and becomes true after at least one pack reports `SUCCESSFULLY_LOADED`.
Offering or accepting a pack is not enough. A pack already loaded before StarScript began
observing the connection is not reconstructed from the client.

Spigot updates this state at `MONITOR` priority. If you query `hasresourcepack` from the same
resource-pack event at normal priority, it can still reflect the previous status; use the
event's `event-status` directly or defer the follow-up check by one tick.

React to [resourcePack](Skills-Triggers-resourcePack) with `status=SUCCESSFULLY_LOADED` for
completion timing, or [resourcePackResponse](Skills-Triggers-resourcePackResponse) for a
specific pack ID with PacketEvents. See [Paper and Spigot](Paper-and-Spigot#items-conditions-and-saved-player-data).


## Attributes
None.


## Examples
```yaml
Skills:
- message{m="has resource pack"} @trigger ?hasresourcepack
```


## Aliases
None.
