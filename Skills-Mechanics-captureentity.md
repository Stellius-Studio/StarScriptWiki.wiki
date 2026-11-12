## Description
The **"entity in a bucket / pet carrier"** wrapper. Snapshots the target entity's full NBT
(name, slime size, frog/axolotl variant, tamed owner, saddle, age, everything), removes it from
the world, builds a **carrier item**, stamps the snapshot onto that item, and stashes it in a
skill variable. [`releaseentity`](Skills-Mechanics-releaseentity) places it back.

This is the streamlined pair for what
[`getentitysnapshot`](Skills-Mechanics-getentitysnapshot) +
[`generateitem`](Skills-Mechanics-generateitem) + [`setnbt`](Skills-Mechanics-setnbt) +
[`giveitem`](Skills-Mechanics-giveitem) can already do by hand, in two mechanics instead of a
six-line dance. Frog bucket, slime bucket, and pet carrier all fall out of this directly.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| item      | base, i, material, mat, m, type, t | Carrier item token: vanilla, `MythicItem:id`, `Crucible:id`, `Nexo:id`, `ItemsAdder:id` | `BUCKET` |
| var       | variable, slot | **Required**: skill-variable name to stash the carrier under (an item variable, so `giveitem{variable=NAME}` and `slot=var:NAME` both see it) | none |
| model     | custommodeldata, cmd | Custom model data int for the carrier | (none) |
| name      | displayname | MiniMessage display name for the carrier, e.g. `<green>Captured Frog` | (none) |
| lore      |         | `\|`-separated MiniMessage lore lines | (none) |
| keepentity | keep   | `true` snapshots **without** removing the live entity (a "photograph", for duplication) | false |


## Examples
```yaml
FrogBucket:
  Skills:
  - captureentity{item=WATER_BUCKET;var=frog;name=<green>Frog Bucket;model=101} @target
  - giveitem{variable=frog} @trigger

PetCarrier:
  Skills:
  - captureentity{item=MythicItem:pet_carrier;var=pet;lore=<gray>Right-click to release} @target
  - giveitem{variable=pet} @self
```


## Notes
- The captured payload lives under a private item-NBT key, so it survives `giveitem` / inventory
  moves and can't collide with a script's own [`setnbt`](Skills-Mechanics-setnbt) custom compound.
  It's also readable as `getnbt{custom=true;key=starscript-carried-entity}` if you need the raw
  SNBT.
- Players cannot be captured.


## Aliases
`entitytoitem`, `bucketentity`
