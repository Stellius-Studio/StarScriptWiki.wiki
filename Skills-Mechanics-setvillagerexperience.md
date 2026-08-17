## Description
Sets (or adds to) a villager's trading experience points directly.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| experience | xp     | The experience value. Required.                    | none (required) |
| add       |         | If `true`, adds to the villager's current experience instead of replacing it. | `false` |


## Examples
```yaml
GrantExperience:
  Skills:
  - setvillagerexperience{experience=50;add=true} @trigger
```


## See Also
- [setvillagerlevel](Skills-Mechanics-setvillagerlevel) — sets the trade level directly, independent of experience.
