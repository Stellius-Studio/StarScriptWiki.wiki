## Description
Classifies the caster's client mod-loader, read from the client's own `minecraft:brand`
handshake. This is the client's own self-reported brand string, not a cryptographic guarantee —
a modded client can still claim to be vanilla.


## Attributes
| Attribute | Aliases | Description                                                        | Default   |
|-----------|---------|------------------------------------------------------------------------|-----------|
| type      | t       | `VANILLA`, `FORGE`, `FABRIC`, `NEOFORGE`, or `OTHER` (case-insensitive) | `VANILLA` |

`OTHER` covers any reported brand that doesn't match the four recognized loaders (Quilt, LabyMod,
custom clients, etc).


## Examples
```yaml
Skills:
- message{m="Modded client detected"} @trigger ?clienttype{type=FORGE}
- message{m="Playing vanilla"} @trigger ?clienttype{type=VANILLA}
- message{m="Unrecognized client brand"} @trigger ?clienttype{type=OTHER}
```

See also `<script.clienttype>` in [Placeholders](Skills-Placeholders) to read the classification
directly (e.g. for logging or a message) instead of branching on it.


## Aliases
None.


## See Also
- [viewdistance](Skills-Conditions-viewdistance) / [ping](Skills-Conditions-ping) / [clientversion](Skills-Conditions-clientversion) — other client-facing checks.
