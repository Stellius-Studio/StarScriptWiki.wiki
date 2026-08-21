## Description
Ends an [itemfakemodel](Skills-Mechanics-itemfakemodel) (or [itemfakematerial](Skills-Mechanics-itemfakematerial))
illusion on the target holder's `slot=`, re-sending the real item to whoever was seeing the fake.

Either restore mechanic clears either kind of fake — the fake is tracked per holder+slot with no
model-vs-material distinction, so `itemrestoremodel` also clears a material-only fake and vice
versa. Two separate mechanics exist purely so scripts can pair each fake mechanic with a
symmetrically-named restore (`itemfakemodel` ↔ `itemrestoremodel`,
`itemfakematerial` ↔ [itemrestorematerial](Skills-Mechanics-itemrestorematerial)) — not because
the behaviour differs.

If nothing is faked on the given holder+slot, this is a harmless no-op.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| slot | s | Which equipment slot to restore: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, `body`, `saddle` | hand |


## Examples
```yaml
DisguiseBlade:
  Skills:
  - itemfakemodel{model=stellius:cursed_blade;slot=hand;audience=nonselfworld} @self
  - delay 100
  - itemrestoremodel{slot=hand} @self
```


## See Also
- [itemfakemodel](Skills-Mechanics-itemfakemodel) — creates the illusion this mechanic ends.
- [itemfakematerial](Skills-Mechanics-itemfakematerial) — the material-spoofing sibling; also cleared by this mechanic.
- [itemrestorematerial](Skills-Mechanics-itemrestorematerial) — the symmetric alias-named restore for `itemfakematerial`; functionally identical to this mechanic.
