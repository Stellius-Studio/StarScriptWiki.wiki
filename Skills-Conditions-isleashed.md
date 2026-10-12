## Description
True if the target is currently leashed.

Use `ssisleashed` to select the StarScript condition explicitly. MythicMobs registers its own
native `isleashed` condition, which keeps priority for that name.


## Attributes
None.


## Examples
```yaml
Skills:
- message{m="leashed"} @target ?ssisleashed
```


## Aliases
`ssisleashed`
