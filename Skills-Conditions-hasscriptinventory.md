## Description

Checks whether the current inventory event concerns a temporary [script inventory](Skills-Mechanics-scriptinventory) tracked under `group=`. In an inventory click it checks the inventory actually clicked. Other inventory events use the event inventory. The group name must match a name registered with `scriptinventory{op=track;group=...}`. A click in the player's own inventory checks that inventory. Use `scriptinventory{op=untrack;group=...}` in a handler to remove the group from the event's inventory.

```yaml
Skills:
- message{m="Workshop inventory clicked."} @self ~onInventoryClick ?hasscriptinventory{group=workshop}
```
