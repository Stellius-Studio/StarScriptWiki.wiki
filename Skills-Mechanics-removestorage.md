## Description
Deletes a persistent key-value storage entry.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| key       |         | The storage key to delete                          | none (required) |
| scope     |         | `player` (per-caster, players only), `skill` (per-caster, any entity), `global` (shared server-wide), or `custom` (an arbitrary shared group, see `group=` below) | player  |
| group     |         | Group name for `scope=custom` (e.g. a quest party ID); supports placeholders like `<skill.var.x>`, so every caster that resolves to the SAME group name shares the same storage entry. Required when `scope=custom`. | (none) |


## Examples
```yaml
ClearPlayerCoins:
  Skills:
  - removestorage{key=coins} @trigger
```

```yaml
# Delete the quest progress value shared by every member of the same party.
ClearPartyQuestProgress:
  Skills:
  - removestorage{key=quest_progress;scope=custom;group=<skill.var.party_id>} @trigger
```


## Aliases
None.


## See Also
- [setstorage](Skills-Mechanics-setstorage): write a value to storage.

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
