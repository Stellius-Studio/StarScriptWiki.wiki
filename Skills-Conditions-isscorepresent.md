## Description

True if an entry has a set score in an existing objective on the main scoreboard.
An explicitly stored zero counts as present; an unset score does not. The check
does not create objectives or set scores.

Works on Paper and Spigot. A missing objective or invalid entry returns false.
Checks off the main thread return false; use a synchronous skill context.
A mechanic line's `sync=true` alone is insufficient: its conditions may be
checked before that mechanic moves to the main thread.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| objective | o | Existing objective name. Supports placeholders. | Required |
| entry | e | Scoreboard entry string. Supports placeholders. A supplied placeholder resolving blank fails. | Evaluated player's name, or evaluated entity's UUID |

## Examples

```yaml
QuestProgressExists:
  Conditions:
  - isscorepresent{objective=quest_progress} true
  Skills:
  - message{m="Your quest progress has been initialized."} @self
```

```yaml
GlobalCounterExists:
  Conditions:
  - isscorepresent{objective=rounds;entry=completed} true
  Skills:
  - message{m="The completed-round counter exists."} @self
```

## Aliases

None.
