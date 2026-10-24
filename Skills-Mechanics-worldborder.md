## Description
Resizes and/or repositions a world border (defaults to the caster's world).

To check whether proposed island or build bounds fit inside the current
border, use the [`withinworldborder`](Skills-Conditions-withinworldborder)
condition. That check is available in Free and Premium from 1.1.3.6 and does
not modify the border or load chunks.

`duration=` and `warningtime=` are in **ticks**. Paper accepts warning time in ticks; Spigot's
API accepts whole seconds, so StarScript rounds up. For example, `warningtime=21` becomes a
two-second warning on Spigot. See [Paper and Spigot](Paper-and-Spigot#other-mechanic-details).


## Attributes
| Attribute       | Aliases | Description                                                  | Default |
|-----------------|---------|--------------------------------------------------------------|---------|
| world           |         | The name of the world to modify                              | the caster's/target's world |
| size            |         | The new border size (diameter, in blocks)                    | unchanged |
| duration        |         | Ticks over which to gradually resize to `size=` (`0` = instant) | 0       |
| centerx         |         | New border center X coordinate (requires `centerz=` too)     | unchanged |
| centerz         |         | New border center Z coordinate (requires `centerx=` too)     | unchanged |
| warningdistance |         | Distance (blocks) from the border at which the red warning overlay appears | unchanged |
| warningtime     |         | Ticks before border movement at which the warning appears; Spigot rounds up to whole seconds | unchanged |
| damageamount    |         | Damage per second dealt to players outside the border         | unchanged |
| damagebuffer    |         | Distance (blocks) outside the border before damage starts     | unchanged |


## Examples
```yaml
ShrinkBorder:
  Skills:
  - worldborder{size=500;duration=200} @trigger
```
> Gradually shrinks the world border to 500 blocks over 200 ticks (10 seconds).

```yaml
RecenterBorder:
  Skills:
  - worldborder{centerx=0;centerz=0} @trigger
```


## Aliases
None.
