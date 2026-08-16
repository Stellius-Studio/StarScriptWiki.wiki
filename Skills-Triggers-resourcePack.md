## Description
Fires when a player responds to a server resource pack prompt (`PlayerResourcePackStatusEvent`).
Only ever reports one status per player, with no way to tell which pack a response was for — if
you're sending multiple packs independently (`id=` on [sendresourcepack](Skills-Mechanics-sendresourcepack)),
use [resourcePackResponse](Skills-Triggers-resourcePackResponse) instead, which exposes the pack id.


## Config
| Attribute | Description                                                       | Default |
|-----------|-----------------------------------------------------------------------|---------|
| status    | Only fire if the status matches (e.g. `ACCEPTED`, `DECLINED`, `SUCCESSFULLY_LOADED`, `FAILED_DOWNLOAD`) | any     |


## Skill Variables
| Variable      | Description                    |
|-----------------|--------------------------------------|
| `event-status`    | The resource pack response status name |


## Examples
```yaml
Skills:
- message{m="<red>You declined the resource pack."} @trigger ~onResourcePack{status=DECLINED}
```


## See Also
- [resourcePackResponse](Skills-Triggers-resourcePackResponse) — per-pack status via PacketEvents, for multi-pack setups.
