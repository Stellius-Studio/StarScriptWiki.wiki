## Description
Sets an item's equip behavior: which slot it equips to, its equip sound, and whether it's
dispensable/swappable/damages on hurt.


## Attributes
| Attribute     | Aliases | Description                                                                 | Default |
|---------------|---------|------------------------------------------------------------------------------------|---------|
| slot          |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| equipslot     |         | Slot this item equips to when worn: `head`, `chest`, `legs`, `feet`, `hand`, `offhand`, `body` | hand (required) |
| equipsound    |         | Namespaced sound key played on equip                                               | none    |
| assetid       |         | Namespaced asset ID for the equip model                                            | none    |
| dispensable   |         | Whether a dispenser can equip this item onto a mob                                 | true    |
| swappable     |         | Whether right-clicking swaps this item into the slot                               | true    |
| damageonhurt  |         | Whether the item takes durability damage when its wearer is hurt                   | true    |
| cameraoverlay |         | Namespaced key for a camera overlay texture (e.g. pumpkin overlay)                 | none    |


## Examples
```yaml
MakeCustomHelmet:
  Skills:
  - equippablecomponent{equipslot=head;equipsound="minecraft:item.armor.equip_iron";damageonhurt=false} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
