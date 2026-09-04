## Description
Sets Bukkit metadata (the legacy `Metadatable` API, the same one behind Skript's own "metadata
value X of Y" set effect) on the caster or targeted entity. This is in-memory, entity-scoped data,
cleared on server restart or entity unload, not persistent NBT/PDC storage.


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|-----------------------------------------|---------|
| key       |         | The metadata key name                     | none (required) |
| value     |         | The value to store, resolved fresh per cast (always stored as a string) | none |


## Examples
```yaml
Skills:
- setmetadata{key=lastAction;value=<script.unixtime>} @self ~onInteract
```


## Aliases
None.
