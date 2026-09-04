## Description
Fires when a player places a block (`BlockPlaceEvent`). The target is the placed block's
location.


## Config
| Attribute | Description                                                    | Default |
|-----------|-----------------------------------------------------------------------|---------|
| block     | [Block matcher](Skills-Scripts#block-matcher-filters) on the placed block (e.g. `TNT,OBSIDIAN`) | any     |


## Skill Variables
| Variable      | Description                  |
|-----------------|------------------------------------|
| `event-block`    | The placed block's material name    |


## Examples
```yaml
Skills:
- message{m="<red>Placing TNT is not allowed here!"} @self ~onBlockPlace{block=TNT}
```


## See Also
- [blockBreak](Skills-Triggers-blockBreak): the breaking equivalent.
