## Description
Sets a player-head item's owning profile — name, UUID, and skin texture. Only affects items;
skull blocks/mannequins/players aren't covered.


## Attributes
| Attribute         | Aliases | Description                                                              | Default |
|--------------------|---------|----------------------------------------------------------------------------------|---------|
| slot               |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| name               |         | Profile name shown for the head                                                  | none    |
| id                 |         | Profile UUID (as a string)                                                       | none    |
| texturevalue       |         | Base64 skin texture blob                                                         | none    |
| texturesignature   |         | Texture signature, only meaningful alongside `texturevalue=`                     | none    |


## Examples
```yaml
MakeCustomHead:
  Skills:
  - profilecomponent{slot=head;name="CustomHead";texturevalue="<base64texture>"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
