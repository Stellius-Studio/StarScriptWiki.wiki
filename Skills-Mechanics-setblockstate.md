## Description
Sets one BlockData state (e.g. `facing`, `waterlogged`, `axis`) on the block at the target
location, keeping every other state and the block type unchanged.


## Attributes
| Attribute | Aliases           | Description                                              | Default |
|-----------|-------------------|-------------------------------------------------------------|---------|
| key       |                   | The state name                                                | none (required) |
| value     |                   | The state value as it appears in the blockdata string (e.g. `true`/`north`/`3`) | none (required) |
| physics   |                   | Whether to trigger a physics/neighbor update                  | true    |

Alias: `setblockdatatag`.


## Examples
```yaml
Skills:
- setblockstate{key=waterlogged;value=true} @targetlocation
- setblockstate{key=facing;value=north} @targetlocation
```


## Aliases
`setblockdatatag`
