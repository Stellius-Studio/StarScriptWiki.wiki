## Description
Writes one NBT tag on the tile entity (chest, sign, spawner, etc.) at the target location.
Blocks with no tile entity (e.g. stone) fail with `INVALID_TARGET`.


## Attributes
| Attribute | Aliases | Description                                                            | Default |
|-----------|---------|-------------------------------------------------------------------------------|---------|
| key       |         | The NBT tag's name                                                             | none (required) |
| value     |         | The value to write                                                             | none (required) |
| type      |         | `byte`/`short`/`int`/`long`/`float`/`double`/`string`/`boolean`/`uuid`         | string  |


## Examples
```yaml
Skills:
- setblocknbt{key=CustomName;value="{\"text\":\"Loot Chest\"}"} @targetlocation
```


## Aliases
None.
