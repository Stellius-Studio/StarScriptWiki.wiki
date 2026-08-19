## Description
Parses a full blockdata string (e.g. `minecraft:chest[facing=north,waterlogged=true]`) and
merges every state it explicitly sets onto the block at the target location. The block's
current type must match the parsed blockdata's type.


## Attributes
| Attribute | Aliases | Description                                        | Default |
|-----------|---------|------------------------------------------------------------|---------|
| data      |         | The blockdata string to merge                                | none (required) |
| physics   |         | Whether to trigger a physics/neighbor update                 | true    |


## Examples
```yaml
Skills:
- mergeblockdata{data="minecraft:chest[facing=north,waterlogged=true]"} @targetlocation
```


## Aliases
None.
