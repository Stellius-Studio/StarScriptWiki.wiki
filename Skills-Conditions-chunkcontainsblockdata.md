## Description
True if the chunk containing the target location has at least one block matching the given
blockdata string. Useful to check before looping every block in a chunk.


## Attributes
| Attribute | Aliases | Description                                                                          | Default |
|-----------|---------|-------------------------------------------------------------------------------------------|---------|
| data      |         | The blockdata string to check for, e.g. `minecraft:sand` or `minecraft:chest[facing=north]` — unset states act as wildcards | none (required) |


## Examples
```yaml
Skills:
- message{m="This chunk has sand."} @targetlocation ?chunkcontainsblockdata{data=minecraft:sand} 
```


## Aliases
None.
