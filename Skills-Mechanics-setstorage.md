## Description
Writes a string value to persistent key-value storage, scoped to the casting player, the
casting entity, the whole server, or an arbitrary shared group.

`value` supports MythicMobs placeholders (e.g. `<caster.name>`, `<skill.var.x>`), resolved
against the caster at cast time.

Writes are cached in memory immediately and persisted to disk asynchronously, so this never blocks
the calling skill.


## Attributes
| Attribute | Aliases | Description                                      | Default |
|-----------|---------|-----------------------------------------------------|---------|
| key       |         | The storage key                                     | none (required) |
| value     |         | The value to store, with placeholders resolved        | (empty) |
| scope     |         | `player` (per-caster, players only), `skill` (per-caster, any entity), `global` (shared server-wide), or `custom` (an arbitrary shared group; see `group=` below) | player  |
| group     |         | Group name for `scope=custom` (e.g. a quest party ID), supporting placeholders like `<skill.var.x>`, so every caster that resolves to the SAME group name shares the same storage entry. Required when `scope=custom`. | (none) |


## Examples
```yaml
SetPlayerCoins:
  Skills:
  - setstorage{key=coins;value=100} @trigger
```

```yaml
SetGlobalEventFlag:
  Skills:
  - setstorage{key=serverevent;value=active;scope=global} @trigger
```

```yaml
# Every member of the same quest party shares ONE progress value, keyed by a party ID stored
# earlier in <skill.var.party_id> - regardless of which party member's cast writes it.
SetPartyQuestProgress:
  Skills:
  - setstorage{key=quest_progress;value=3;scope=custom;group=<skill.var.party_id>} @trigger
```


## Aliases
None.


## See Also
- [getstorage](Skills-Mechanics-getstorage): read a stored value into a skill variable.
- [removestorage](Skills-Mechanics-removestorage): delete a stored value.
- [incrementstorage](Skills-Mechanics-incrementstorage): add to/subtract from a numeric stored value.
- [`<script.storage.KEY>`](Skills-Placeholders#scriptstoragekey) and `%starscript_storage_<key>%`:
  read a stored value as a placeholder.

## Dynamic keys

`key` accepts Mythic placeholders, resolved for each cast or condition check:

```yaml
Skills:
- setstorage{key=quest.<skill.var.quest_id>.stage;value=1}
- incrementstorage{key=quest.<skill.var.quest_id>.stage;amount=1}
- getstorage{key=quest.<skill.var.quest_id>.stage;var=stage;default=0}
- message{m="Quest stage two is saved."} @self ?hasstorage{key=quest.<skill.var.quest_id>.stage;value=2}
- removestorage{key=quest.<skill.var.quest_id>.stage}
```

Keys must be nonblank and at most 255 Java characters. Control characters, `<`/`>`,
`UNDEFINED` and unresolved `%placeholder%` text are rejected. Keys are not silently
trimmed or truncated. Invalid keys return `INVALID_CONFIG` from mechanics and false
from `hasstorage`, without accessing storage. Keep user-selected names validated and
use a script-specific prefix. Owner scopes and literal keys keep the same storage layout.
Dynamic keys do not add multi-key transactions or change asynchronous persistence.
