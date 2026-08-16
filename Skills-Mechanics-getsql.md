## Description
Reads a SQL-backed variable and exposes it as a skill variable, so later `Skills:` lines in the
same cast chain can read it via `<skill.var.NAME>`.


## Attributes
| Attribute | Aliases | Description                                                | Default |
|-----------|---------|----------------------------------------------------------------|---------|
| var       |         | The variable name to read                                       | none (required) |
| as        | var_out | The skill variable name to store the result in                  | same as `var` |
| default   |         | Fallback value if the variable is unset                         | (empty) |
| scope     |         | `global`, `player`, `skill`, or `custom` (an arbitrary shared group — see `group=` below) — must match how it was written | global  |
| group     |         | Group name for `scope=custom` (e.g. a quest party ID) — supports placeholders like `<skill.var.x>`, so every caster that resolves to the SAME group name shares the same value. Required when `scope=custom`. | (none) |
| table     |         | Read from an arbitrary table instead of StarScript's own `script_vars` — see [setsql's Custom tables section](Skills-Mechanics-setsql#custom-tables). Always an uncached, synchronous read (a custom table may be written by something other than StarScript). | (unset — uses `script_vars`) |
| keycolumn |         | Column holding the row's key, when `table=` is set               | `var_name` |
| valuecolumn |       | Column holding the row's value, when `table=` is set             | `var_value` |
| ownercolumn |       | Column holding the owner scope, when `table=` is set. Set to an empty string to opt out of an owner column entirely. | `owner_uuid` |


## Examples
```yaml
ReadRedScore:
  Skills:
  - getsql{var=score_red;default=0} @trigger
  - message{m="<red>Red team score: <skill.var.score_red>"} @trigger
```

```yaml
# Read the quest progress value shared by every member of the same party.
ReadPartyQuestProgress:
  Skills:
  - getsql{var=quest_progress;default=0;scope=custom;group=<skill.var.party_id>} @trigger
  - message{m="<aqua>Party quest progress: <skill.var.quest_progress>"} @trigger
```

```yaml
ReadBalance:
  Skills:
  - getsql{table=economy;var=<caster.uuid>;as=balance;default=0;ownercolumn=} @trigger
  - message{m="<gold>Balance: <skill.var.balance>"} @trigger
```


## Aliases
None.


## See Also
- [setsql](Skills-Mechanics-setsql) — write a value; see its Custom tables section for `table=`.
- [getmongo](Skills-Mechanics-getmongo) / [getredis](Skills-Mechanics-getredis) — same shape, MongoDB/Redis-backed.
