## Description
True if the target has a custom name string set, regardless of whether that name is currently
visible above the entity. Distinct from `customnamevisible`, which checks visibility, not
presence.


## Attributes
None.


## Examples
```yaml
Skills:
- message{m="named"} @target ?hascustomname
```


## Aliases
None.
