## Description

Commits up to 32 storage changes in one database transaction. Use this for credits,
resources, account transfers, or a conditional update spanning several keys. Values are
read from the database after earlier local writes finish, and the cache changes only after
commit. This mechanic waits for the database; it is intended for meaningful state changes.

```yaml
Skills:
  - storagetransaction{entries=[{"owner":"group:team.red","key":"tickets","op":"add","value":"-2","min":"0"},{"owner":"group:team.blue","key":"tickets","op":"add","value":"2","max":"100"}];var=trade}
  - |-
    message{m="Result: <skill.var.trade>"} @self
```

For common numeric operations use [mathstorage](Skills-Mechanics-mathstorage) or
[transferstorage](Skills-Mechanics-transferstorage). They use the same transaction engine.

## Attributes

| Attribute | Description | Default |
| --- | --- | --- |
| entries | A list of entry maps, usually an existing `$changes` collection or JSON. | Required |
| id | Optional durable idempotency key. Reusing it with the same entries returns `REPLAY`; different entries return `ID_CONFLICT`. | None |
| var | Result prefix. `<skill.var.storage>` is the reason, `_success` is text true/false, `_values` is a typed list, and `_0`, `_1`, etc. are individual values. | storage |

Each entry supports:

| Field | Description |
| --- | --- |
| owner | `caster`, `global`, a UUID, `group:name`, or `var:NAME` containing a player/UUID. |
| key | Validated storage key. |
| op | `set`, `add`, `remove`, or `check`. |
| value | New string for set, or signed decimal delta for add. A null set removes the key. |
| expect | If present, the old string must match exactly. JSON null requires the key to be absent. |
| default | Starting number for an absent add key. Defaults to 0. Existing malformed numbers fail. |
| min / max | Optional inclusive numeric bounds on the resulting value. |

Entries run in order; later entries see earlier changes in the same batch. Any failed
comparison, bound or database write rolls back the entire batch. Decimals use `BigDecimal`,
with up to 38 digits and eight decimal places; binary floating-point rounding is not used.
Keep precise decimal inputs as strings, as in the example; numbers already rounded by
upstream floating-point variables cannot recover their original precision here. Values are
limited to 1 MB per entry and 4 MB per transaction.

Results include `SUCCESS`, `REPLAY`, `CONFLICT`, `ID_CONFLICT`, `BELOW_MINIMUM`,
`ABOVE_MAXIMUM`, `INVALID_VALUE`, `INVALID_CONFIG`, `STORAGE_ERROR`, and `UNKNOWN_COMMIT`.
Only use returned values after `_success=true`. A connection failure during commit can
leave the outcome uncertain; retry the same `id` and identical entries to determine it
without applying the transaction twice. Without an id, do not blindly repeat an uncertain
payment. IDs contain 1-128 letters/digits or `_.:-`, beginning with a letter/digit.

## Persistence and shared databases

SQLite and MySQL transactions use a database lock row. Receipts are stored in
`script_transactions` and survive restarts. There is no automatic receipt expiry; retain
receipts for at least the full retry window and include this table in backups.

Use these mechanics for every writer of an economy balance. Ordinary `setstorage` and
item transactions retain their existing asynchronous persistence contracts. Across servers,
use `getstorage{fresh=true}` when a fresh balance is needed; ordinary cached reads can be
stale. This does not register a Vault economy or atomically coordinate player inventory
files with SQL. MySQL integration has not yet been tested with two running servers.
