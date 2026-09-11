## Description
Kicks a player with an optional reason.


## Attributes
| Attribute | Aliases | Description                       | Default |
|-----------|---------|-------------------------------------|---------|
| reason    | r       | The kick reason shown to the player | none    |


## Examples
```yaml
KickAfk:
  Skills:
  - kick{reason="Kicked for being AFK"} @trigger
```


## Aliases
None.

`reason` accepts placeholders resolved for each selected player, for example
`kick{reason=<skill.var.arg-reason>} @Value{var=arg-player}`. Omitting it retains the server
default kick message.
