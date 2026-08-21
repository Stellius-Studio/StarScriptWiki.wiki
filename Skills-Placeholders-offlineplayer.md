## Description
`<offlineplayer.UUID_OR_NAME.name>` / `.uuid` / `.var.KEY` — looks up a player by UUID or name,
whether or not they're currently online, and reads read-only info about them.

This is deliberately **not** a targeter — MythicMobs' whole skill-execution model requires a
live entity to `@target`, which an offline player fundamentally doesn't have. There is no way to
cast a mechanic "at" an offline player through this placeholder. For actually doing something to
an offline player (granting a reward, applying an effect), see
[queueskill](Skills-Mechanics-queueskill), which persists a pending skill cast and fires it via
MythicMobs' own skill-casting API the next time they join.

Storage reads (`.var.KEY`) work because StarScript's persistent storage is keyed by player UUID
regardless of online status — the same storage `getstorage`/`setstorage` read and write.


## Syntax
Three positional dotted segments after `offlineplayer`:

1. **Identifier** — a UUID string (preferred, exact) or a player name.
2. **Field** — `name`, `uuid`, or `var`.
3. **Storage key** — only when field is `var`, the key to read.


## Examples
```yaml
- message{m="Looking up <offlineplayer.<trigger.uuid>.name>"} @self ~onInteract

- message{m="Their balance: <offlineplayer.Notch.var.balance>"} @self
```


## Notes
- Name-based identifier lookup only resolves players this server has already seen (a cached-only
  lookup, to avoid blocking on a Mojang API request during placeholder resolution). UUID lookup
  always works.
- Read-only. There is no `<offlineplayer.*>` write form — use `setstorage{...}` directly with a
  known UUID if you need to write to an offline player's storage.


## See Also
- [queueskill](Skills-Mechanics-queueskill) — the way to actually affect an offline player.
- [getstorage](Skills-Mechanics-getstorage) / [setstorage](Skills-Mechanics-setstorage) — the underlying persistent storage this placeholder reads from.
