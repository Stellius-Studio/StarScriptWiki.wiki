## Description
Changes a block's material while translating whatever [BlockData](Skills-Mechanics-getblockstate)
states carry over between the old and new type, e.g. an east-facing upper-half oak stair becomes
an east-facing upper-half birch stair, without listing every state by hand.
[mergeblockdata](Skills-Mechanics-mergeblockdata) deliberately refuses a material change (the old
and new block must already be the same type); `swapblock` exists specifically for the case that
refuses.

Any state key from the old block that the new material doesn't support is silently dropped, with no
error for e.g. swapping a stair for a plain block that has no `facing`/`half`/`shape`.

If the old AND new block are both tile entities (chest, sign, spawner, etc.), the old block's full
NBT compound is captured before the swap and re-applied to the new tile entity afterward. If only
one side is a tile entity (or neither is), no NBT carryover is attempted.


## Attributes
| Attribute | Aliases      | Description                                        | Default |
|-----------|--------------|------------------------------------------------------------|---------|
| material  | block, type, mat, m, b, t | The new material to swap the block to                        | none (required) |
| physics   |              | Whether to trigger a physics/neighbor update                 | true    |


## Examples
```yaml
# Recolor a stair in place - facing/half/shape all carry over automatically.
RecolorStair:
  Skills:
  - swapblock{material=birch_stairs} @targetlocation
```

```yaml
# Chest -> barrel keeps its inventory contents (both are tile entities).
ChestToBarrel:
  Skills:
  - swapblock{material=barrel} @targetlocation
```


## Aliases
None.


## See Also
- [mergeblockdata](Skills-Mechanics-mergeblockdata): same-type state merging (no material change).
- [getblockstate](Skills-Mechanics-getblockstate) / [setblockstate](Skills-Mechanics-setblockstate): read/write one state at a time.
- [getblocknbt](Skills-Mechanics-getblocknbt) / [mergeblocknbt](Skills-Mechanics-mergeblocknbt): tile-entity NBT, one tag at a time or a full compound.
