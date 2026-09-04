## Description
Sets a villager's trade level directly (1=Novice through 5=Master). Unlike vanilla progression,
this does not require experience or successful trades, and the badge/level shown above their head
updates immediately.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| level     |         | 1-5. Required.                                      | none (required) |


## Examples
```yaml
MakeMasterVillager:
  Skills:
  - setvillagerlevel{level=5} @trigger
```


## See Also
- [setvillagerexperience](Skills-Mechanics-setvillagerexperience): sets/adds trading experience points.
