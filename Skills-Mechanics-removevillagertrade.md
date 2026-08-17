## Description
Removes one trade from a villager's offer list by its `tradeslot=` (matching
[addvillagertrade](Skills-Mechanics-addvillagertrade)'s own addressing — see
[getvillagertrades](Skills-Mechanics-getvillagertrades) to inspect current offers/slots first).
Also clears any `playerlimit=`/`totallimit=` tracked for that slot.

Deliberately does NOT compact the trade list — removing slot 3 out of 5 does not shift slots 4
and 5 down to become 3 and 4. Doing so would silently reattach any tracked limit to the wrong
trade, since limits are keyed by slot number. Instead the removed slot is replaced with a locked,
always-unavailable placeholder offer, so every OTHER slot's numbering never moves.
[addvillagertrade](Skills-Mechanics-addvillagertrade)`{tradeslot=N;...}` on that same slot later
reuses/overwrites the placeholder normally.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| tradeslot |         | 1-10, the slot to remove. Required.                 | none (required) |


## Examples
```yaml
RemoveThirdTrade:
  Skills:
  - removevillagertrade{tradeslot=3} @trigger
```


## See Also
- [addvillagertrade](Skills-Mechanics-addvillagertrade) — adds/replaces a trade at a given slot.
