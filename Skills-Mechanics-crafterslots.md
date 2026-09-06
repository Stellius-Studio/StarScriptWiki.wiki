## Description
Enables, disables, toggles or reads the input slots of a vanilla crafter. Disabled
slots use Minecraft's normal crafter behavior, including which slots accept input.

The target must be a crafter block in an already loaded chunk. This mechanic does
not trigger crafting or change recipes.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| operation | action, mode | `set`, `toggle`, or `get` / `read`. | `set` |
| slots | slot | Zero-based slots `0` to `8`, numbered left to right, top to bottom. Accepts single slots, inclusive ranges, comma-separated combinations, `all`, or `*`. | `all` |
| disabled | | For `set`: `true` disables selected slots; `false` enables them. | `true` |
| var | variable | Skill variable receiving comma-separated disabled slot IDs within the selection, after any successful operation. An empty string means none are disabled. | `crafterslots` |

All attributes except `var` support placeholders resolved at cast time.

## Examples

```yaml
CrafterTopRowOnly:
  Skills:
  - crafterslots{slots=0-2;disabled=false} @Location{world=world;x=103;y=64;z=200}
  - crafterslots{slots=3-8;disabled=true} @Location{world=world;x=103;y=64;z=200}

EnableCrafter:
  Skills:
  - crafterslots{slots=all;disabled=false} @Location{world=world;x=103;y=64;z=200}

ToggleCrafterCorners:
  Skills:
  - crafterslots{operation=toggle;slots=0,2,6,8} @Location{world=world;x=103;y=64;z=200}

InspectCrafter:
  Skills:
  - crafterslots{operation=get;var=disabled} @Location{world=world;x=103;y=64;z=200}
  - consolemessage{message="Disabled crafter slots=<skill.var.disabled>"}
```

## Notes

- A slot containing an item cannot be disabled. If any selected slot would disable
  an occupied slot, the entire mechanic call fails without applying other selected
  slot changes or consuming items.
- Invalid slot numbers, reversed ranges and values other than `true` / `false`
  are rejected without applying changes.

## Aliases

- [x] setcrafterslots

## See Also

- [`getblocknbt`](Skills-Mechanics-getblocknbt)
- [Paper crafter API](https://jd.papermc.io/paper/1.21.11/org/bukkit/block/Crafter.html)
