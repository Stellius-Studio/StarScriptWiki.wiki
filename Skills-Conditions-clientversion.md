## Description
Compares the casting player's real client protocol version (via PacketEvents, not the server's
own reported MC version; a client connected through ViaVersion/multi-version proxying can differ
from the server's version) against a target release. Requires the [PacketEvents](https://www.spigotmc.org/resources/packetevents.80279/)
plugin installed; see [Mechanics](Skills-Mechanics) for other PacketEvents-only additions.

Inline-comparator syntax, matching MythicMobs' own `healthpercent{p=<50}` convention: the
comparator symbol is embedded directly in `version=`, not a separate field. Also supports an
inclusive `LOWtoHIGH` range form.

Covers Mojang's newer year.quarter releases too (`26.1`, `26.2`, ...) since the release-name table
is built directly from PacketEvents' own `ClientVersion` enum, so there's nothing StarScript-side to keep in
sync as new versions ship.

A version string doesn't need to match an exact release name. If there's no entry for the exact
patch you write (e.g. `1.21.1`, which shares its protocol version with plain `1.21` and has no
constant of its own), it automatically falls back to the nearest ancestor release that does. This
isn't an approximation: patches that share a constant are genuinely protocol-identical, so the
fallback resolves to the exact same check either way.


## Attributes
| Attribute | Aliases | Description                                                                                        | Default |
|-----------|---------|--------------------------------------------------------------------------------------------------------|---------|
| version   | v       | Target release, with an optional leading `>=`/`<=`/`>`/`<` comparator, OR an inclusive `LOWtoHIGH` range | (empty) |


## Examples
```yaml
Skills:
- message{m="Update your client!"} @trigger ?clientversion{version=<1.20}
- message{m="On the latest release"} @trigger ?clientversion{version=>=26.1}
- message{m="Exactly 1.21.11"} @trigger ?clientversion{version=1.21.11}
- message{m="On a 1.21.x release"} @trigger ?clientversion{version=1.21.1to1.21.11}
```


## Aliases
None.


## See Also
- [viewdistance](Skills-Conditions-viewdistance) / [ping](Skills-Conditions-ping) / [clienttype](Skills-Conditions-clienttype): other client-facing checks.
