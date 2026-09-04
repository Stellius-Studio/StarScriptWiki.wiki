## Description
Fires when a player harvests a block (e.g. a fully-grown crop) with the harvest tool interaction
(`PlayerHarvestBlockEvent`). The target location is the harvested block.


## Config
| Attribute | Description                                     | Default |
|-----------|-----------------------------------------------------|---------|
| block     | [Block matcher](Skills-Scripts#block-matcher-filters) on the harvested block (e.g. `wheat[age=7]` for a fully-grown crop) | any     |


## Skill Variables
| Variable      | Description                        |
|-----------------|-----------------------------------------|
| `event-block`     | The material name of the harvested block  |


## Examples
```yaml
Skills:
- message{m="<green>Harvested!"} @self ~onHarvestBlock{block=WHEAT}
```

```yaml
# Only fires for a fully-grown wheat crop (age 7 = ripe).
Skills:
- message{m="<gold>Ripe wheat harvested!"} @self ~onHarvestBlock{block=wheat[age=7]}
```
