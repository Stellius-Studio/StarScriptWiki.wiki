## Description

Checks the item stack that triggered the skill. StarScript reads the item exposed by triggers
such as `~onItemPickup`, `~onItemDrop`, `~onInventoryClick`, and `~onInteract`. It also
reads the attached item when a MythicMobs or Crucible skill provides one. The condition fails
when the cast has no triggering item.

`types=` uses Mythic's item matcher. A comma-separated list matches any entry. You can
mix vanilla materials, MythicMobs or Crucible item IDs, Minecraft item tags such as
`#minecraft:logs`, and wildcard patterns. For example, `*_sword` matches vanilla sword
materials and custom item IDs ending in `_sword`.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| types | type, t, material, mat, m, item, i | Comma-separated filters for Mythic's item matcher. | none |
| mythictype | | Comma-separated exact MythicMobs or Crucible item IDs. Use `*` for any Mythic item. | none |
| strict | exact, e | Suppresses vanilla material-name matches for Mythic items. | false |
| vanillaonly | vanilla | Excludes stacks with a Mythic item ID from the `types=` matcher. | false |

Supply `types=`, `mythictype=`, or both. When both are present, the same stack must satisfy both.

## Examples

```yaml
Skills:
- message{m="Picked up <skill.var.event-amount>."} @self ~onItemPickup ?triggerItem{m=Mythic,Items,*_sword}
- message{m="You clicked a Mythic iron sword."} @self ~onInventoryClick ?triggeritem{types=IRON_SWORD;mythictype=*}
```

## See Also

- [triggeritemmaterial](Skills-Conditions-triggeritemmaterial) checks material and Mythic IDs with optional slot selection.
- [Item amounts](Skills-Triggers#item-amounts) explains `<skill.var.event-amount>`.
