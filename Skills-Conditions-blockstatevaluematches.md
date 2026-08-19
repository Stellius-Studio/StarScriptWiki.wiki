## Description
True if the target location's block has the given BlockData state and its raw string value
equals `value=` (case-insensitive — state values are always lowercase enum/boolean/number
tokens).


## Attributes
| Attribute | Aliases | Description         | Default |
|-----------|---------|----------------------------|---------|
| key       |         | The state name to check      | none (required) |
| value     |         | The value to compare against | none (required) |

Alias: `blockdatatagmatches`.


## Examples
```yaml
Skills:
- message{m="This block faces north."} @targetlocation ?blockstatevaluematches{key=facing;value=north} 
```


## Aliases
`blockdatatagmatches`
