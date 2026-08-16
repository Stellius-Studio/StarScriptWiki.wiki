## Description
Deletes a SQL-backed variable.


## Attributes
| Attribute | Aliases | Description                                                | Default |
|-----------|---------|----------------------------------------------------------------|---------|
| var       |         | The variable name to delete                                     | none (required) |
| scope     |         | `global`, `player`, `skill`, or `custom` (an arbitrary shared group — see `group=` below) — must match how it was written | global  |
| group     |         | Group name for `scope=custom` (e.g. a quest party ID) — supports placeholders like `<skill.var.x>`, so every caster that resolves to the SAME group name shares the same value. Required when `scope=custom`. | (none) |
| table     |         | Delete from an arbitrary table instead of StarScript's own `script_vars` — see [setsql's Custom tables section](Skills-Mechanics-setsql#custom-tables). | (unset — uses `script_vars`) |
| keycolumn |         | Column holding the row's key, when `table=` is set               | `var_name` |
| valuecolumn |       | Column holding the row's value, when `table=` is set             | `var_value` |
| ownercolumn |       | Column holding the owner scope, when `table=` is set. Set to an empty string to opt out of an owner column entirely. | `owner_uuid` |


## Examples
```yaml
ClearRedScore:
  Skills:
  - unsetsql{var=score_red} @trigger
```

```yaml
# Delete the quest progress value shared by every member of the same party.
ClearPartyQuestProgress:
  Skills:
  - unsetsql{var=quest_progress;scope=custom;group=<skill.var.party_id>} @trigger
```


## Aliases
None.


## See Also
- [setsql](Skills-Mechanics-setsql) — write a value; see its Custom tables section for `table=`.
- [unsetmongo](Skills-Mechanics-unsetmongo) / [unsetredis](Skills-Mechanics-unsetredis) — same shape, MongoDB/Redis-backed.
