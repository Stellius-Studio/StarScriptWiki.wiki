## Description
Sets a firework rocket item's flight duration and the explosion effects it launches with.


## Attributes
| Attribute      | Aliases | Description                                                              | Default |
|-----------------|---------|----------------------------------------------------------------------------------|---------|
| slot            |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| flightduration  |         | Flight duration, clamped 0-255                                                   | 1       |
| explosions      |         | `;`-delimited explosion entries — see below                                      | none    |

**`explosions=` entry syntax**: `;`-delimited `shape:colors:fadecolors:trail:twinkle` entries,
where `shape` is one of `ball`, `largeball`, `star`, `creeper`, `burst`; `colors`/`fadecolors` are
`,`-separated hex `RRGGBB` colors; and `trail`/`twinkle` are `true`/`false`.


## Examples
```yaml
MakeCelebrationRocket:
  Skills:
  - fireworkscomponent{flightduration=2;explosions="star:FF0000,FFD700:FFFFFF:true:true;burst:00FF00::false:false"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
