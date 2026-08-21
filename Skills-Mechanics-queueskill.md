## Description
Persists a named skill to auto-cast the next time the given (possibly offline) player joins.

This exists because MythicMobs' skill-execution model has no way to cast a skill "at" a player
who isn't currently a live entity — an offline player has no `Entity` to target. `queueskill`
sidesteps that by writing the skill name to persistent storage now, and firing it for real once
the player actually logs in.

Multiple queued skills per player are supported — each `queueskill` call appends to the list
rather than overwriting it, so several rewards/effects can be queued independently and all fire
on the next join.

`name=` resolution can trigger a one-time Mojang lookup for a player this server has never seen
before — this is expected and handled safely off the main thread, so it won't cause lag. `uuid=`
is exact and never triggers a lookup.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| uuid | | The target player's UUID (exact, preferred) | one of uuid=/name= required |
| name | | The target player's name (resolved to a UUID, works even for players who've never joined) | one of uuid=/name= required |
| skill | | The internal MythicMobs skill name to cast on join | none (required) |


## Examples
```yaml
# Grant a login reward the next time this player joins, even if they're offline right now.
GrantLoginReward:
  Skills:
  - queueskill{uuid=<trigger.uuid>;skill=GiveWelcomeKit} @trigger

# Queue by name for a player who's never joined this server before.
PreRegisterReward:
  Skills:
  - queueskill{name=SomePlayerName;skill=GiveBetaReward} @self
```


## Aliases
None.


## See Also
- [offlineplayer](Skills-Placeholders-offlineplayer) — read info/stored data about an offline player (read-only companion to this write-side mechanic).
