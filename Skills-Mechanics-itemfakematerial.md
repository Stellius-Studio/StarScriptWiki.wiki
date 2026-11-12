## Description
Makes an item appear as a different material to a chosen audience, via PacketEvents. Purely
client-side: the real item on the server is never changed. Sibling of
[itemfakemodel](Skills-Mechanics-itemfakemodel), sharing the same holder-vs-audience distinction,
`slot=`/`track=`/`base=`/`duration=`/`targetcreative=` attributes, and persistence behaviour; see
that page for the full explanation of those. This page only covers what's different: swapping the
item's **material** instead of (or alongside) its model.

`model=` may be combined with `material=` on the same cast: the material is applied first, then
the model, to the same display item.

Meta that doesn't apply to the new material (e.g. durability damage on a non-damageable type) is
silently dropped when re-applied by Bukkit. This is usually invisible, but a spoof between very
different item classes (a sword to a block, say) may lose the custom name or lore in the illusion.
Test the specific pairing rather than assuming it carries over cleanly.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency); see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| material | mat, type, t, item, i | Material to show instead of the real one (e.g. `wooden_sword`). Required. | none (required) |
| model | m | Optional model to ALSO apply to the spoofed material: same syntax as [itemfakemodel](Skills-Mechanics-itemfakemodel)'s `model=` | unset |
| slot | s | Which equipment slot on the holder to fake: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, `body`, `saddle` | hand |
| audience | | Who sees the fake: see [itemfakemodel](Skills-Mechanics-itemfakemodel) for the full list of values | unset (skill's own targets) |
| radius | r | Radius for `audience=nearby` | 32 |
| targetcreative | | If `false`, creative-mode players are always skipped from the audience | false |
| track | | `item`/`exact`/`slot`: see [itemfakemodel](Skills-Mechanics-itemfakemodel) | item |
| base | | `track=slot` only: see [itemfakemodel](Skills-Mechanics-itemfakemodel) | unset |
| duration / ticks / dura | | Ticks until the fake auto-restores; `0` = persistent | 0 |


## Examples
```yaml
# Real netherite sword renders as a wooden one to opponents; the wielder still sees netherite.
CamouflageWeapon:
  Skills:
  - itemfakematerial{material=wooden_sword;slot=hand;audience=nonselfworld;duration=200} @self
```

```yaml
# Combine a material swap with a model override on the same fake.
FancyDisguise:
  Skills:
  - itemfakematerial{material=stick;model=stellius:enchanted_wand;slot=hand;audience=world} @self
```


## See Also
- [itemfakemodel](Skills-Mechanics-itemfakemodel): the model-spoofing sibling of this mechanic; explains the holder-vs-audience distinction and all shared attributes in full.
- [itemrestorematerial](Skills-Mechanics-itemrestorematerial) / [itemrestoremodel](Skills-Mechanics-itemrestoremodel): ends the illusion.
- [setfakeblock](Skills-Mechanics-setfakeblock): the block equivalent of a client-only illusion.
