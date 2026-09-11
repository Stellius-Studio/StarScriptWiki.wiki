## Description
Bans an online/offline player profile or literal IP address with a placeholder-aware reason and duration.


## Attributes
| Attribute | Aliases | Description                                                        | Default  |
|-----------|---------|----------------------------------------------------------------------|----------|
| reason    | r       | Placeholder-aware reason shown to the player                                   | Banned   |
| ip        |         | If `true`, bans the player's IP address instead of their profile     | false    |
| kick      |         | If `true`, immediately kicks the player if they're online             | true     |
| expires   | duration | Placeholder-aware seconds or duration such as `2h30m`. Omit, `-1`, or `0` for permanent; maximum ten years          | permanent |


## Examples
```yaml
BanCheater:
  Skills:
  - ban{reason=Cheating;expires=86400} @trigger
```
> Bans the trigger's player for 24 hours (86400 seconds) with the reason "Cheating".

```yaml
BanIpPermanent:
  Skills:
  - ban{reason="Repeat offender";ip=true} @trigger
```
> Permanently bans the player's IP address.


## Aliases
None.

## Offline profiles and literal IPs

`player=var:arg-player` accepts a typed offlineplayer variable. Cached names or UUIDs also
work; uncached name lookups are not performed. With no `player`, the entity target is used.
`ip=true;address=127.0.0.2` uses a strict literal IPv4/IPv6 address and never resolves a
hostname. Without `address`, IP mode requires an online player with an available address.
`kick=true` disconnects matching online players after the ban succeeds.

`var=moderation` records `SUCCESS` or `INVALID_CONFIG` (default variable: `ban`).

```yaml
Skills:
  - ban{player=var:arg-player;reason=<skill.var.arg-reason>;duration=<skill.var.arg-duration>;var=moderation}
  - ban{ip=true;address=127.0.0.2;reason=Maintenance;duration=30m;kick=false}
```
