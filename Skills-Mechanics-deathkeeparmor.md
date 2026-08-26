## Description
Bound to `~onDeath`, snapshots the dying player's worn armor and any matching drops (by NBT type
suffix) into storage for later restoration, applying a durability penalty to each. Pair with
`restoredeathkeep` on `~onRespawn` to give everything back.


## Attributes
| Attribute         | Aliases | Description                                                              | Default |
|--------------------|---------|---------------------------------------------------------------------------|---------|
| key                 |         | Storage key prefix — must match the paired `restoredeathkeep` call's `key=` | deathkeep |
| durabilitypenalty   |         | Fraction of max durability lost from each kept item                         | 0.25 |
| slots               |         | Semicolon-separated `SLOT:suffix1,suffix2` entries — a drop is kept if its `mythicmobs:type` NBT contains one of a slot's suffixes AND the player was wearing a non-air item in that slot at death | `chest:_Chestplate,_Tunic;legs:_Leggings,_Boots;head:_Helmet;feet:_Belt` |


## Examples
```yaml
Skills:
- deathkeeparmor @self ~onDeath
```


## Aliases
None.
