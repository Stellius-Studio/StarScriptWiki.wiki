## Description
Sets the arm-swing animation played when this item is used.

The same syntax works on Paper and Spigot. On Minecraft versions with the original
`swing_animation` component, StarScript writes that component. On 26.3 it writes the same type
and duration to both `attack_animation` and `interact_animation`.

The newer components do not reproduce the old behavior for dropped items, and `/swing` selects
its animation independently. These are Minecraft-version differences rather than platform
differences. See the [26.3 release notes](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3)
and [Paper and Spigot](Paper-and-Spigot#items-conditions-and-saved-player-data).


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| slot      |         | Which item to affect: see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| type      |         | Animation type: `none`, `whack`, `stab`                                          | whack   |
| duration  |         | Animation duration, in ticks                                                     | 6       |


## Examples
```yaml
MakeStabbyDagger:
  Skills:
  - swinganimationcomponent{type=stab;duration=4} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem): the full `slot=` reference, and how to target the item that triggered a script.
