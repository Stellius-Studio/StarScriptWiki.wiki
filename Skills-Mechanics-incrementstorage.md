## Description
Reads a persistent storage value as a number, adds an amount (positive or negative), and writes
the result back. An unset or non-numeric existing value is treated as `default=` (itself `0` by
default) — set `default=` when a counter needs to start somewhere other than zero the first time
it's incremented.


## Attributes
| Attribute | Aliases | Description                                                    | Default |
|-----------|---------|------------------------------------------------------------------|---------|
| key       |         | The storage key to increment                                       | none (required) |
| amount    |         | Amount to add (use a negative number to decrement)                  | 1       |
| default   |         | Starting value used when the stored value is unset or non-numeric   | 0       |
| var       |         | Optional skill variable to receive the new value                    | (not set) |
| scope     |         | `player` (per-caster, players only), `skill` (per-caster, any entity), `global` (shared server-wide), or `custom` (an arbitrary shared group — see `group=` below) | player  |
| group     |         | Group name for `scope=custom` (e.g. a quest party ID) — supports placeholders like `<skill.var.x>`, so every caster that resolves to the SAME group name shares the same storage entry. Required when `scope=custom`. | (none) |


## Examples
```yaml
AddScore:
  Skills:
  - incrementstorage{key=score;amount=5;var=score} @trigger
  - message{m="<aqua>New score: <skill.var.score>"} @trigger
```

```yaml
SubtractScore:
  Skills:
  - incrementstorage{key=score;amount=-3} @trigger
```

```yaml
# Every member of the same quest party increments ONE shared counter.
AddPartyQuestProgress:
  Skills:
  - incrementstorage{key=quest_progress;amount=1;scope=custom;group=<skill.var.party_id>} @trigger
```

```yaml
# Lives counter that should start at 3 the first time it's ever touched, not 0.
LoseLife:
  Skills:
  - incrementstorage{key=lives;amount=-1;default=3;var=lives} @trigger
  - message{m="<red>Lives left: <skill.var.lives>"} @trigger
```


## Aliases
- [x] decrementstorage
