## Description

Runs when a player left- or right-clicks a MythicMobs NPC or a Citizens NPC. If Citizens is installed, StarScript detects it automatically. On Paper, Mythic NPC left clicks include click attempts against invulnerable NPCs and interaction hitboxes. Spigot requires a left click to reach its damage event.

A Mythic mob with `Options.Despawn: NPC` is recognized automatically and uses its Mythic mob ID. Other mobs can opt in with `StarScriptNPC.Id`, which accepts 1–96 letters, digits, underscores, periods or hyphens. The default stable key is `mythic:<id>`. Set `StarScriptNPC.Key` to `mythic:<id>` or `citizens:<uuid>` when multiple appearances should share NPC state.

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| provider | | `mythic` or `citizens`, or a comma-separated list. | Any |
| id | npc | NPC ID or stable key, or a comma-separated list. | Any |
| action | | `left` or `right`, or a comma-separated list. | Any |
| cancel | | Cancel the underlying click during inline handling. | `false` |

The player is the caster. The clicked NPC is both `@trigger` and the default target. Use `@self` to address the player.

| Skill variable | Description |
| --- | --- |
| `npc-id` | Citizens numeric ID, configured Mythic NPC ID, or internal Mythic mob ID. |
| `npc-key` | Stable identity used by [NPC and conversation flags](Skills-Mechanics-scriptflag). Citizens uses `citizens:<uuid>`. |
| `npc-provider` | `mythic` or `citizens`. |
| `npc-name` | NPC name. |
| `npc-action` | `left` or `right`. |
| `npc-entity-uuid` | UUID of the current entity. |

```yaml
GardenGuide:
  Type: INTERACTION
  StarScriptNPC:
    Id: garden-guide
  Options:
    Despawn: persistent
```

```yaml
GardenGreeting:
  Skills:
  - message{m="Welcome to the garden."} @self ~onNpcInteract{provider=mythic;id=garden-guide;action=right}
```
