## Description
Pardons (unbans) a player by name or IP.


## Attributes
| Attribute | Aliases | Description                                              | Default |
|-----------|---------|------------------------------------------------------------|---------|
| ip        |         | If `true`, pardons the player's IP address instead of their profile | false   |


## Examples
```yaml
UnbanPlayer:
  Skills:
  - pardon @trigger
```

```yaml
UnbanIp:
  Skills:
  - pardon{ip=true} @trigger
```


## Aliases
- [x] unban

## Offline profiles and literal IPs

`player=var:arg-player` accepts a typed offlineplayer variable, cached name or UUID. The
player does not need to be online. `ip=true;address=127.0.0.2` pardons a literal IPv4/IPv6
address without a player lookup. Omitting these attributes retains entity-target behavior.
`var` defaults to `pardon` and receives `SUCCESS` or `INVALID_CONFIG`.

```yaml
Skills:
  - pardon{player=var:arg-player;var=moderation}
  - pardon{ip=true;address=127.0.0.2}
```
