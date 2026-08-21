## Description
Ends an [itemfakematerial](Skills-Mechanics-itemfakematerial) (or [itemfakemodel](Skills-Mechanics-itemfakemodel))
illusion on the target holder's `slot=`, re-sending the real item to whoever was seeing the fake.

Functionally identical to [itemrestoremodel](Skills-Mechanics-itemrestoremodel) — either restore
mechanic clears either kind of fake, since the fake is tracked per holder+slot with no
model-vs-material distinction. This mechanic exists as the symmetrically-named counterpart to
`itemfakematerial`, for scripts that want each fake paired with a matching restore name.

If nothing is faked on the given holder+slot, this is a harmless no-op.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| slot | s | Which equipment slot to restore: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, `body`, `saddle` | hand |


## Examples
```yaml
CamouflageWeapon:
  Skills:
  - itemfakematerial{material=wooden_sword;slot=hand;audience=nonselfworld} @self
  - delay 100
  - itemrestorematerial{slot=hand} @self
```


## See Also
- [itemfakematerial](Skills-Mechanics-itemfakematerial) — creates the illusion this mechanic ends.
- [itemfakemodel](Skills-Mechanics-itemfakemodel) — the model-spoofing sibling; also cleared by this mechanic.
- [itemrestoremodel](Skills-Mechanics-itemrestoremodel) — the symmetric alias-named restore for `itemfakemodel`; functionally identical to this mechanic.
