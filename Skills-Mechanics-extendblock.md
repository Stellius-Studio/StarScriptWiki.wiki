## Description
Walks from the target location in a given direction through a run of "pass-through" block types,
placing a block at the first air/cave-air/water block it finds (waterlogging it if the stopping
block was water). Useful for extending a run of blocks (ladders, vines, scaffolding, torches on
a wall) without a loop construct.


## Attributes
| Attribute    | Aliases            | Description                                                              | Default |
|---------------|---------------------|---------------------------------------------------------------------------|---------|
| passthrough   | through             | Comma-separated list of materials to walk THROUGH                           | the target block's own material |
| place         | material, m, mat, block, b, type, t | Material to place at the stopping point (reuses the target block's own BlockData, so a directional block like a ladder keeps its facing) | the target block's own material |
| direction     | face, dir           | A `BlockFace` name (e.g. `DOWN`, `UP`, `NORTH`)                              | DOWN |
| maxdistance   | max                 | Maximum blocks to walk before giving up                                     | 32 |
| var           | variable            | Optional skill variable set to `true` when a block is placed, or `false` when the extension fails | none |


## Examples
```yaml
Skills:
- extendblock{direction=DOWN} @targetedLocation
```

Use `var` when a later step should run only after placement succeeds:

```yaml
Skills:
- extendblock{direction=DOWN;var=placed} @targetedLocation
- message{m="Block placed."} @self ?variableequals{var=skill.placed;value=true}
```


## Aliases
None.
