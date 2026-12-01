## Description
Checks the resolved item's vanilla material, Mythic item ID, or both. Supply `types=` for
materials and `mythictype=` for exact MythicMobs or Crucible item IDs. Comma-separated entries
within each parameter are alternatives. When you use both parameters, the same item must
satisfy both.

When you omit `slot=` on `~onInteract`, the condition uses the item captured from the event's
own hand, including an empty offhand. Use `slot=hand` or `slot=offhand` to inspect the current
contents of an equipment slot.


## Attributes
| Attribute | Aliases   | Description                                                              | Default |
|-----------|-----------|---------------------------------------------------------------------------|---------|
| types     | type, t, material, mat, m, i | Comma-separated vanilla material names. | none |
| mythictype | | Comma-separated MythicMobs or Crucible item IDs. Use `*` for any Mythic item. | none |
| slot      |           | Equipment slot (`hand`, `offhand`, `head`, `chest`, `legs`, `feet`), numeric inventory index, `trigger` for the event item, or `var:NAME` for a skill variable containing an item. | the triggering item if any, else `hand` |


## Examples
```yaml
Skills:
- message{m="<aqua>That's a stone axe."} @self ~onInventoryClick ?triggeritemmaterial{types=STONE_AXE}
- message{m="You have a Mythic iron sword in your offhand."} @self ~onInteract ?triggeritemmaterial{types=IRON_SWORD;mythictype=*;slot=offhand}
```


## Aliases
None.

## See Also

- [triggeritem](Skills-Conditions-triggeritem) uses Mythic's matcher on the triggering stack, including tags and wildcards.
