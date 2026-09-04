## Description
Fires when a player fills a bucket from the world (`PlayerBucketFillEvent`).


## Config
| Attribute | Description                                    | Default |
|-----------|-----------------------------------------------------|---------|
| block     | [Block matcher](Skills-Scripts#block-matcher-filters) on the block filled from | any     |


## Skill Variables
| Variable      | Description               |
|-----------------|---------------------------------|
| `event-block`    | The source block's material name  |


## Examples
```yaml
Skills:
- message{m="<aqua>Bucket filled from <skill.var.event-block>."} @self ~onBucketFill{block=WATER}
```


## See Also
- [bucketEmpty](Skills-Triggers-bucketEmpty): the emptying equivalent.
