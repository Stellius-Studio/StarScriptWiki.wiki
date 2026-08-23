## Description
Makes a music-disc-like item playable in a jukebox.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| song      |         | Namespaced jukebox song key (e.g. `minecraft:13`)                                | none (required) |


## Examples
```yaml
MakeCustomMusicDisc:
  Skills:
  - jukeboxplayablecomponent{song="minecraft:pigstep"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
