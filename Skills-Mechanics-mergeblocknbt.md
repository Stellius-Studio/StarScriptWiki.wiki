## Description
Merges a full raw NBT compound string (NBT-API's SNBT syntax) into the tile entity at the
target location.


## Attributes
| Attribute | Aliases | Description                                | Default |
|-----------|---------|----------------------------------------------------|---------|
| compound  |         | The raw SNBT compound string to merge, e.g. `{CustomName:"{\"text\":\"Loot Chest\"}",Lock:"key"}` | none (required) |


## Examples
```yaml
Skills:
- mergeblocknbt{compound="{CustomName:\"{\\\"text\\\":\\\"Loot Chest\\\"}\"}"} @targetlocation
```


## Aliases
None.
