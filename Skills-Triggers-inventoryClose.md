## Description
Fires when a player closes an inventory (`InventoryCloseEvent`).


## Config
| Attribute | Description                                          | Default |
|-----------|-----------------------------------------------------------|---------|
| type      | Only fire if the inventory type matches (e.g. `CHEST`, `ANVIL`) | any     |


## Skill Variables
| Variable     | Description             |
|----------------|------------------------------|
| `event-type`     | The inventory type name    |


## Examples
```yaml
Skills:
- message{m="<aqua>Closed a chest!"} @self ~onInventoryClose{type=CHEST}
```


## See Also
- [inventoryOpen](Skills-Triggers-inventoryOpen): the counterpart trigger.

## Menu identity and title

Use `menu=` (alias `script=`) to match a StarScript menu's script name, case-insensitively.
`title=` matches the event view's current title exactly, including legacy color codes. These
filters supplement the existing `type=` filter.

The context also supplies `<skill.var.event-menu>` (empty for ordinary/external inventories),
`<skill.var.event-title>`, and `<skill.var.event-size>` (top inventory slots). Open events read
the incoming event inventory, even when the player's current window is still the previous one.
Menu identity remains independent of the display title. These are event-time observations;
an open event can still be cancelled by another listener.
