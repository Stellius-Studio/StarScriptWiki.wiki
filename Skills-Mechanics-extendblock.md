## Description
Walks from the target location in a given direction through a run of "pass-through" block types,
placing a block at the first air/cave-air/water block it finds (waterlogging it if the stopping
block was water). Useful for extending a run of blocks — ladders, vines, scaffolding, torches on
a wall — without a loop construct.


## Attributes
| Attribute    | Aliases            | Description                                                              | Default |
|---------------|---------------------|---------------------------------------------------------------------------|---------|
| passthrough   | through             | Comma-separated list of materials to walk THROUGH                           | the target block's own material |
| place         | material, m         | Material to place at the stopping point (reuses the target block's own BlockData, so a directional block like a ladder keeps its facing) | the target block's own material |
| direction     | face, dir           | A `BlockFace` name (e.g. `DOWN`, `UP`, `NORTH`)                              | DOWN |
| maxdistance   | max                 | Maximum blocks to walk before giving up                                     | 32 |


## Examples
```yaml
Skills:
- extendblock{direction=DOWN} @targetedLocation
```


## Aliases
None.
