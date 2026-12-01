## Description
Fires when a player drops an item (`PlayerDropItemEvent`).

Covers hotbar Q/Ctrl-Q, drops from inventory slots, dropping the cursor stack outside the
inventory window, and other inventory actions that fire this event. Use
[`@droppeditems`](Skills-Targeters-droppeditems) to target the dropped ground-item entity.
For effects requiring an item already spawned into the world, use `~onItemDrop{delay=1}`.


## Config
| Attribute | Description                                                    | Default |
|-----------|-----------------------------------------------------------------------|---------|
| item      | Material filter, comma-separated list allowed (e.g. `DIRT,COBBLESTONE`) | any     |


## Skill Variables
| Variable      | Description                    |
|-----------------|--------------------------------------|
| `event-item`     | The dropped item's material name      |
| `event-item-object` | The dropped item stack, available to triggering-item mechanics |
| `event-amount` | Number of items in the dropped stack when the event fires. |


## Examples
```yaml
Skills:
- message{m="<gray>Don't drop your diamonds!"} @self ~onItemDrop{item=DIAMOND}
```


## See Also
- [droppeditems](Skills-Targeters-droppeditems): the dropped item entity and death loot.
- [itemPickup](Skills-Triggers-itemPickup): the pickup equivalent.
