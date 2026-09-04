## Description
Fires when a player takes damage caused by a block (`EntityDamageByBlockEvent`), e.g. cactus,
falling anvils, or lava.


## Config
| Attribute | Description                                    | Default |
|-----------|-----------------------------------------------------|---------|
| block     | [Block matcher](Skills-Scripts#block-matcher-filters) on the damaging block | any     |


## Skill Variables
| Variable       | Description                                              |
|----------------|----------------------------------------------------------|
| `event-cause`    | The `EntityDamageEvent.DamageCause` name                |
| `event-damage`   | The raw damage amount                                    |
| `event-block`    | The damaging block's type name (only if a block is known) |


## Examples
```yaml
Skills:
- message{m="<red>Ouch, that cactus hurt!"} @self ~onDamageByBlock{block=CACTUS}
```
