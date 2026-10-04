## Description
Removes (or restores) a specific player from the server-list ping's hover list of online players.

On Spigot, this removes the player from Bukkit's ping list and can also change the reported
online count. Paper changes its listed-player sample. See
[Paper and Spigot](Paper-and-Spigot#text-and-server-list-display).


## Attributes
| Attribute | Aliases | Description                                  | Default |
|-----------|---------|-----------------------------------------------|---------|
| state     |         | `true` to hide the player, `false` to unhide them | true    |


## Examples
```yaml
HidePlayerFromPing:
  Skills:
  - hidefromserverlist @trigger
```

```yaml
UnhidePlayerFromPing:
  Skills:
  - hidefromserverlist{state=false} @trigger
```


## Aliases
None.
