## Description
Fires when a player stops using an item. Paper uses `PlayerStopUsingItemEvent`. Spigot samples
item use once per tick and reports when the previous item stops being used or changes.

On Spigot, very short transitions can be missed, `event-ticks` is the last sampled use duration,
and `cancel=true` cannot undo the change. The trigger's `item=` filter is currently applied
only on Paper. Use a condition on `event-item` for a filter that works on both platforms:

```yaml
StoppedBow:
  Skills:
  - message{m="<gray>Bow use stopped."} @self ~onStopUsingItem ?stringmatches{value=<skill.var.event-item>;pattern=^BOW$}
```

See [Paper and Spigot](Paper-and-Spigot#trigger-differences).


## Config
| Attribute | Description                                       | Default |
|-----------|-----------------------------------------------------|---------|
| item      | Paper: only fire if the used item matches this material name. Spigot: use an `event-item` condition instead. | any     |


## Skill Variables
| Variable      | Description                       |
|-----------------|----------------------------------------|
| `event-item`      | The material name of the used item        |
| `event-ticks`     | How many ticks the item was held for        |


## Examples
```yaml
Skills:
- message{m="<aqua>Stopped using item after <skill.var.event-ticks> ticks"} @self ~onStopUsingItem
```
