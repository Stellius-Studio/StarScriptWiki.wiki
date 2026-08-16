## Description
Writes a typed value to the SQL-backed variable store (SQLite or MySQL, per `Storage.Type` in
config.yml), scoped globally (shared server-wide, the default — suited to scoreboard-style stats
like `score_red`), per-player, or per-skill-caster (any entity, not just players).

`val`/`value` supports MythicMobs placeholders (e.g. `<caster.name>`, `<skill.var.x>`), resolved
against the caster at cast time.

Writes are cached in memory immediately and persisted asynchronously, so this never blocks the
calling skill — **except** when `table=` is set (see below), which always writes straight
through, uncached.


## Attributes
| Attribute | Aliases | Description                                                       | Default |
|-----------|---------|-------------------------------------------------------------------------|---------|
| var       |         | The variable name                                                        | none (required) |
| val       | value   | The value to store — placeholders resolved                              | (empty) |
| type      |         | `STRING`, `INT`, `FLOAT`, or `BOOL` — governs how `addsql` parses it later. Ignored when `table=` is set. | STRING  |
| scope     |         | `global` (shared server-wide), `player` (per-caster, players only), `skill` (per-caster, any entity), or `custom` (an arbitrary shared group — see `group=` below) | global  |
| group     |         | Group name for `scope=custom` (e.g. a quest party ID) — supports placeholders like `<skill.var.x>`, so every caster that resolves to the SAME group name shares the same value. Required when `scope=custom`. | (none) |
| table     |         | Write to an arbitrary table instead of StarScript's own `script_vars` — see [Custom tables](#custom-tables) below. | (unset — uses `script_vars`) |
| keycolumn |         | Column holding the row's key, when `table=` is set                      | `var_name` |
| valuecolumn |       | Column holding the row's value, when `table=` is set                    | `var_value` |
| ownercolumn |       | Column holding the owner scope, when `table=` is set. Set to an empty string to opt out of an owner column entirely (a global-only table). | `owner_uuid` |


## Examples
```yaml
SetRedScore:
  Skills:
  - setsql{var=score_red;val=27;type=FLOAT} @trigger
```

```yaml
SetPlayerCoins:
  Skills:
  - setsql{var=coins;val=100;type=INT;scope=player} @trigger
```

```yaml
# Every member of the same quest party shares ONE progress value.
SetPartyQuestProgress:
  Skills:
  - setsql{var=quest_progress;val=3;type=INT;scope=custom;group=<skill.var.party_id>} @trigger
```


## Custom tables
`table=`/`keycolumn=`/`valuecolumn=`/`ownercolumn=` redirect the write to a table other than
StarScript's own `script_vars` — auto-created (`CREATE TABLE IF NOT EXISTS`) with the given
column names the first time it's written to. Table/column names are validated against a strict
identifier allowlist (letters, digits, underscore, must start with a letter or underscore) — an
invalid name fails with `INVALID_CONFIG` rather than being used in the query.

```yaml
# Writes into its own 'economy' table instead of script_vars, auto-created on first write.
SetBalance:
  Skills:
  - setsql{table=economy;var=<caster.uuid>;value=500;ownercolumn=} @trigger
```

Custom-table reads/writes always bypass StarScript's in-memory cache (unlike the default
`script_vars` path) — a custom table may be written by something other than StarScript (see
[~onServerStorageUpdate](Skills-Triggers-serverStorageUpdate)), so every read/write goes straight
to the database.


## Aliases
None.


## See Also
- [getsql](Skills-Mechanics-getsql) — read a variable into a skill variable.
- [unsetsql](Skills-Mechanics-unsetsql) — delete a variable.
- [addsql](Skills-Mechanics-addsql) — add to/subtract from a numeric variable.
- [setmongo](Skills-Mechanics-setmongo) / [setredis](Skills-Mechanics-setredis) — same shape, MongoDB/Redis-backed.
- [~onServerStorageUpdate](Skills-Triggers-serverStorageUpdate) — react when a custom table's row changes, including externally-made changes.
