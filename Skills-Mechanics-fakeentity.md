## Description

Shows a static living mob model to one player at the targeted location. It does not create a real server entity. Aliases: `spawnfakeentity`, `summonfakeentity`.

Use invisible glowing shulkers for coloured cube outlines. Right-clicks can call a skill with the clicking player as caster and trigger, and the fake entity's location as `@Origin`. The callback must check its own game or application rules.

Requires PacketEvents. See [Per-player fake blocks and entities](Skills-FakeVisuals) for requirements, callback variables, colours, supported entity types and lifecycle details.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| id | | Required entry ID within its group. | none |
| group | | Group used for replacement and cleanup. | `default` |
| viewer | player | `caster`, `self`, `trigger`, an online player's UUID, or their exact name. | `caster` |
| type | t | Spawnable living Bukkit entity type, such as `SHULKER` or `SHEEP`. | `SHULKER` |
| invisible | | Hide the model; it can still have a glowing outline. | `false` |
| glowing | glow | Enable the glowing outline. | `false` |
| color | colour, glowcolor | Minecraft named team colour, such as `GREEN` or `RED`. | `WHITE` |
| duration | ticks, d | Lifetime in server ticks. `0` lasts until removed; negative values are invalid. | `0` |
| oninteract | onclick | Skill called on the viewer's main-hand right-click within six blocks. | none |
| tag | | String passed to the callback as `<skill.var.fake-tag>`. | empty |

Recasting the same viewer, group and ID replaces the model and its colour team. These models have no server AI, collision, damage, drops or pathfinding, and cannot be MythicMobs entity targets. Use `goto` on real mobs for movement.

## Examples

```yaml
ShowMove:
  Skills:
  - fakeentity{id=move-e4;group=board-hints;type=SHULKER;invisible=true;glowing=true;color=GREEN;duration=200;oninteract=ChooseSquare;tag=e4} @Location{world=world;x=10.5;y=65;z=10.5}

ChooseSquare:
  Skills:
  - message{m="You selected <skill.var.fake-tag>."} @self
```

## See Also

- [removefakeentities](Skills-Mechanics-removefakeentities): remove models and their private colour teams.
- [setfakeblock](Skills-Mechanics-setfakeblock): per-player block previews.
- [Per-player fake blocks and entities](Skills-FakeVisuals): callback variables, validation and lifecycle.
