## Description
Compares the casting player's CLIENT-configured view distance (their own video-settings slider —
not the server's send/simulation distance) against a target chunk count. Inline-comparator syntax,
matching MythicMobs' own `healthpercent{p=<50}` convention.


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------|---------|
| distance  | d       | Target chunk count, with an optional leading `>=`/`<=`/`>`/`<` comparator (no symbol = exact match) | (empty) |


## Examples
```yaml
Skills:
- message{m="Low view distance detected"} @trigger ?viewdistance{distance=<6}
- particle{p=flame;amount=50} @trigger ?viewdistance{distance=>=16}
```

See also `<script.viewdistance>` in [Placeholders](Skills-Placeholders) to read the value
directly instead of comparing it.


## Aliases
None.


## See Also
- [ping](Skills-Conditions-ping) / [clientversion](Skills-Conditions-clientversion) / [clienttype](Skills-Conditions-clienttype) — other client-facing checks.
