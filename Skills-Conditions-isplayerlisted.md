## Description

True if the evaluated target player is listed in the caster player's tab list.
Both the caster and target must be players. This checks the server's player-list
state, rather than physical entity visibility or a StarScript fake entry.

Requires `Player.isListed(Player)` (Paper). Returns false when the API is
unavailable or the condition runs off the main thread. Use a synchronous skill
context. In `Conditions:`, the evaluated player is the caster, so it checks the
caster's own listing; `TargetConditions:` compares each target to the caster.
A mechanic line's `sync=true` alone is insufficient: its conditions may be
checked before that mechanic moves to the main thread.

## Attributes

None.

## Examples

```yaml
ListedPlayers:
  TargetConditions:
  - isplayerlisted true
  Skills:
  - message{m="The caster can see your player-list entry."} @PlayersInRadius{r=10}
```

## Aliases

None.
