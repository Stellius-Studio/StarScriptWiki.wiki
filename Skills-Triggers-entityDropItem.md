## Description
Fires when a non-player entity creates an item drop (`EntityDropItemEvent`), such as a
villager throwing an item. The dropping entity is the caster, trigger, and default entity target.
Use [`@droppeditems`](Skills-Targeters-droppeditems) to select the item entity itself.

Players use [`~onItemDrop`](Skills-Triggers-itemDrop). Death loot uses the death triggers
described on [droppeditems](Skills-Targeters-droppeditems); it does not rely on this event.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| item | Material filter, comma-separated list allowed. | any |
| entity | Dropping entity type, e.g. `VILLAGER`. | any |


## Skill Variables
| Variable | Description |
|----------|-------------|
| `event-entity` | The dropping entity's type name. |
| `event-item` | The dropped item's material name. |
| `event-item-object` | The dropped item stack. |


## Examples
```yaml
Skills:
- setglowing{g=true} @droppeditems ~onEntityDropItem{entity=VILLAGER;delay=1}
```

The one-tick delay lets the item finish spawning. Cancelled drops are excluded.


## See Also
- [itemDrop](Skills-Triggers-itemDrop): player inventory drops.
- [droppeditems](Skills-Targeters-droppeditems): item targeting and death loot.
