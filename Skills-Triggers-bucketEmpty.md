## Description
Fires when a player empties a bucket into the world (`PlayerBucketEmptyEvent`).


## Config
| Attribute | Description                       | Default |
|-----------|----------------------------------------|---------|
| block     | [Block matcher](Skills-Scripts#block-matcher-filters) on the block clicked | any     |


## Skill Variables
| Variable      | Description               |
|-----------------|---------------------------------|
| `event-block`    | The clicked block's material name |


## Examples
```yaml
Skills:
- message{m="<aqua>You placed a fluid on <skill.var.event-block>."} @self ~onBucketEmpty
```


## See Also
- [bucketFill](Skills-Triggers-bucketFill): the filling equivalent.
