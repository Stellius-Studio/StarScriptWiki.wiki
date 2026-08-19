## Description
True if the tile entity at the target location has the given NBT tag set.


## Attributes
| Attribute | Aliases | Description         | Default |
|-----------|---------|----------------------------|---------|
| key       |         | The NBT tag's name to check | none (required) |


## Examples
```yaml
Skills:
- message{m="This chest has a custom name."} @targetlocation ?hasblocknbt{key=CustomName} 
```


## Aliases
None.
