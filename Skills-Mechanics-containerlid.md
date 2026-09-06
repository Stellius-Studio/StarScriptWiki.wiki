## Description
Controls the lid of an existing chest, trapped chest, ender chest, barrel or shulker
box. Opening holds the lid open until it is closed again. This plays the block's
native opening behavior without opening a player's inventory screen or changing contents.

The target is a block location in an already loaded chunk.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| operation | action, state | `open`, `close` / `closed`, `toggle`, or `get` / `read`. Supports placeholders. | `open` |
| var | variable | Skill variable receiving the API's forced-open state, `true` or `false`, after any successful operation. | `containeropen` |

## Examples

```yaml
RevealTreasure:
  Skills:
  - containerlid{operation=open} @Location{world=world;x=100;y=64;z=200}
  - delay 60
  - containerlid{operation=close} @Location{world=world;x=100;y=64;z=200}

ToggleTreasure:
  Skills:
  - containerlid{operation=toggle} @Location{world=world;x=100;y=64;z=200}
  - consolemessage{message="Forced open=<skill.var.containeropen>"}
```

## Notes

- `get` and `toggle` use the API's forced-open flag. They do not count players who
  are currently viewing the container.
- Pair an `open` action with a later `close` in your script. There is no automatic timer.
- For a double chest, target both halves when you need to control both block states.

## Aliases

- [x] setcontainerlid

## See Also

- [`containerlock`](Skills-Mechanics-containerlock)
- [Paper lid API](https://jd.papermc.io/paper/1.21.11/org/bukkit/block/Lidded.html)
