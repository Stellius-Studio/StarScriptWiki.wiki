## Description
True if the target location's block has the given BlockData state (e.g. `facing`,
`waterlogged`, `axis`).


## Attributes
| Attribute | Aliases | Description         | Default |
|-----------|---------|----------------------------|---------|
| key       |         | The state name to check      | none (required) |

Alias: `hasblockdatatag`.


## Examples
```yaml
Skills:
- message{m="This block can be waterlogged."} @targetlocation ?hasblockstate{key=waterlogged} 
```


## Aliases
`hasblockdatatag`
