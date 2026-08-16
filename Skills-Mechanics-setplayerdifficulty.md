## Description
Overrides the world difficulty a player's client displays (F3 screen, and the padlock icon in
menus), via PacketEvents. Purely a display value: the real difficulty rules actually governing
mob spawning/damage/hunger stay whatever the world's true difficulty is — this never changes
gameplay, only what that one player sees.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| difficulty |        | `peaceful`/`easy`/`normal`/`hard`. Required.        | none (required) |
| locked    |         | Whether the client shows the difficulty as locked (the "Lock Difficulty" padlock display). | `false` |


## Examples
```yaml
ShowFakeHardMode:
  Skills:
  - setplayerdifficulty{difficulty=hard;locked=true} @trigger
```


## See Also
- [setserverbrand](Skills-Mechanics-setserverbrand) — another F3-display-only override.
