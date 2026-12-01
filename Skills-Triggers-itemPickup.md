## Description
Fires when a player picks up a dropped item (`EntityPickupItemEvent`, filtered to player pickers
only).


## Config
| Attribute | Description                                                    | Default |
|-----------|-----------------------------------------------------------------------|---------|
| item      | Material filter, comma-separated list allowed (e.g. `DIRT,COBBLESTONE`) | any     |


## Skill Variables
| Variable      | Description                  |
|-----------------|------------------------------------|
| `event-item`     | The picked-up item's material name  |
| `event-item-object` | The stack exposed by the pickup event. |
| `event-amount` | The number of items the player can pick up from the stack. If 2 of 7 items fit, this is `2`. |


## Examples
```yaml
Skills:
- message{m="<green>Lucky find!"} @self ~onItemPickup{item=CAKE}
- message{m="Picked up <skill.var.event-amount>."} @self ~onItemPickup ?triggerItem{m=Mythic,Items,*_sword}
```


## See Also
- [itemDrop](Skills-Triggers-itemDrop): the drop equivalent.
- [triggeritem](Skills-Conditions-triggeritem) filters the pickup stack by item ID, wildcard, or other Mythic item matchers.
