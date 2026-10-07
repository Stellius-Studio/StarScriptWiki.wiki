# MythicCrucible

StarScript supports legacy Crucible versions and the refactored API. Install a MythicCrucible build compatible with your server normally; do not put a separate API jar in the plugins folder.

## Crafting

`~onCrucibleCraft{item=DIAMOND}` runs before the craft completes and can cancel it. The `item` filter and `event-item-type` variable refer to the result's Bukkit material, such as `DIAMOND`, not its Crucible item ID.

The trigger does not guarantee that the player receives the item. The craft may still be cancelled or fail, so do not use it as proof of a completed craft or of the quantity awarded.

## Furniture

These triggers support the `type` filter and expose `event-furniture-type`:

- `~onFurniturePlace`
- `~onFurnitureRemove`
- `~onFurnitureRotate`

When furniture is removed without a player, the event uses the furniture's location.

## Item Tokens

Use `Crucible:<id>` to create, match, or identify Crucible items. The ID is the item name registered with MythicMobs. The token uses the same item lookup as `MythicItem:<id>` and is available when Crucible is enabled.

Existing crafting, furniture, and item-token syntax works with both Crucible APIs; scripts do not need a separate version setting.

## Reloads

Use `~onReload{source=MythicCrucible}` to run a script after Crucible reloads:

```yaml
AfterCrucibleReload:
  Skills:
  - 'log{m="Crucible has reloaded."} ~onReload{source=MythicCrucible}'
```

This covers Crucible's completion event, its standalone reload command, and
reloads caused by MythicMobs. During a MythicMobs reload, the script waits until
StarScript has loaded its new definitions. Available in both editions; see
[reload](Skills-Triggers-reload) for timing, variables and command compatibility.

## See Also

- [Triggers](Skills-Triggers): using event triggers in scripts.
- [Item Rules](Skills-Menus-ItemRules): custom item tokens and metadata rules.
