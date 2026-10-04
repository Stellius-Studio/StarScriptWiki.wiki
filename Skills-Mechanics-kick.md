## Description
Kicks a player with an optional reason.

On Spigot the reason is converted to legacy text. Colors are retained, but custom fonts,
hover and click data are not guaranteed. Paper uses its native component reason.
See [Paper and Spigot](Paper-and-Spigot#text-and-server-list-display).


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
