## Description
True if the target is a tameable entity with an owner set, and that owner is not the caster.
Distinct from a plain "is tamed" check.


## Attributes
None.


## Examples
```yaml
Skills:
- message{m="<red>That's not your pet!"} @self ?ownedbyother
```


## Aliases
None.
