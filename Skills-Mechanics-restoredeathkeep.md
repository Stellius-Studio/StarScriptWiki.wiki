## Description
Bound to `~onRespawn`, restores what `deathkeeparmor` stored on death: the four armor slots go
back onto the player directly, and any additionally-kept items are given (or dropped if the
inventory is full). Clears the stored snapshot after a successful restore.


## Attributes
| Attribute | Aliases | Description                                                | Default |
|-----------|---------|-----------------------------------------------------------------|---------|
| key       |         | Storage key prefix — must match the paired `deathkeeparmor` call's `key=` | deathkeep |


## Examples
```yaml
Skills:
- restoredeathkeep @self ~onRespawn
```


## Aliases
None.
