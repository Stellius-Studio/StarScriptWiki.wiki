## Description
Compares the casting player's round-trip ping in milliseconds against a target. Inline-comparator
syntax, matching MythicMobs' own `healthpercent{p=<50}` convention.


## Attributes
| Attribute | Aliases | Description                                                          | Default |
|-----------|---------|-----------------------------------------------------------------------|---------|
| ms        | ping    | Target ping in milliseconds, with an optional leading `>=`/`<=`/`>`/`<` comparator (no symbol = exact match) | (empty) |


## Examples
```yaml
Skills:
- message{m="High latency detected"} @trigger ?ping{ms=>=200}
- message{m="Great connection"} @trigger ?ping{ms=<30}
```


## Aliases
None.


## See Also
- [viewdistance](Skills-Conditions-viewdistance) / [clientversion](Skills-Conditions-clientversion) / [clienttype](Skills-Conditions-clienttype) — other client-facing checks.
