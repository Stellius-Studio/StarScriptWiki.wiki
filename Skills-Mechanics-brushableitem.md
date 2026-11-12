## Description
Places a **suspicious sand / gravel** block at the target location that drops a **custom item**
when a player brushes it, with optional **weighted extra drops**.

Vanilla handles the brushing itself: the brush speed, the dust particles, the sound, and the
`dusted` visual are all untouched. This mechanic only decides what comes out.

Every item token resolves through the same grammar every other item field uses: a vanilla
material, `MythicItem:id`, `Crucible:id`, `Nexo:id`, or `ItemsAdder:id` (each requires its plugin
installed; an unrecognised/unavailable prefix simply fails to resolve).


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| output    | item, drop, i | The item token dropped when the block is fully brushed. Resolved fresh per cast (supports `<skill.var.x>` etc). | none (required) |
| amount    | a       | Stack size of the `output` drop | 1 |
| extras    | extra   | Comma-separated `token:chance` list; each entry rolled **independently** on brush, e.g. `minecraft:emerald:0.25, Nexo:gold_coin:0.5`. A malformed entry is skipped. | (none) |
| block     | material, type, b, mat, m, t | `SUSPICIOUS_SAND` or `SUSPICIOUS_GRAVEL` | `SUSPICIOUS_SAND` |
| physics   |         | Whether placing the block triggers a neighbour update | true |


## Examples
```yaml
RelicDig:
  Skills:
  # a dig site that always yields a Crucible relic, sometimes an emerald or a coin
  - brushableitem{block=SUSPICIOUS_SAND;output=Crucible:ancient_relic;extras=minecraft:emerald:0.2,Nexo:gold_coin:0.5} @Origin
```

```yaml
# scatter three plain diamond caches in gravel around the caster
BuryCaches:
  Skills:
  - brushableitem{output=minecraft:diamond;amount=1;block=SUSPICIOUS_GRAVEL} @RandomLocationsNearOrigin{amount=3;radius=6}
```


## Notes
- **`~onBlockDropItem` interop**: brushing a suspicious block fires
  [`~onBlockDropItem`](Skills-Triggers-blockDropItem), so a script can still add or remove drops
  on top of this mechanic's output + extras with
  [`addlootitem`](Skills-Mechanics-addlootitem) / [`removelootitem`](Skills-Mechanics-removelootitem)
  bound to `~onBlockDropItem{block=SUSPICIOUS_SAND}`.
- A brushable block placed by this mechanic carries a persistent marker, so the extras roll only
  ever applies to blocks it created; hand-placed vanilla suspicious sand keeps its normal
  archaeology loot.


## Aliases
None.


## See Also
- [`setblocknbt`](Skills-Mechanics-setblocknbt): the low-level tile-entity NBT write this replaces for the brushable-block case.
- [`addlootitem`](Skills-Mechanics-addlootitem) / [`~onBlockDropItem`](Skills-Triggers-blockDropItem): layer extra script-driven drops on top.
