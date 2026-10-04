## Description
Globally hides the player count/hover list in the server-list ping, or restores it.

On Paper, this uses the native hidden-player-count flag, producing the usual `???` display.
On Spigot, it removes listed players and sets maximum players to zero through Bukkit's ping
API. The client display can differ; `???` is not guaranteed. See
[Paper and Spigot](Paper-and-Spigot#text-and-server-list-display).


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| state     |         | `true` to hide the player count/hover list, `false` to restore it | true    |


## Examples
```yaml
HidePlayerCount:
  Skills:
  - serverlistvisibility @trigger
```

```yaml
ShowPlayerCount:
  Skills:
  - serverlistvisibility{state=false} @trigger
```


## Aliases
None.
