## Description
True if the target location's block material is solid. Distinct from `isitemsolid`, which only
checks the caster's main-hand item's material, never a target block.


## Attributes
None.


## Examples
```yaml
Skills:
- message{m="solid ground"} @targetedLocation ?isblocksolid
```


## Aliases
None.
