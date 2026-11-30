## Common Bukkit filters

Add these optional filters to an existing StarScript event trigger. Combine them with its own parameters. Every supplied filter must match before the trigger's cancellation and skill execution are applied.

| Parameter | Checks |
| --- | --- |
| `casterentity` | Bukkit entity type of the caster. |
| `triggerentity` | Bukkit entity type of the trigger entity, the entity addressed by `@trigger` when supplied by the event. |
| `castermob` | Mythic mob ID of the caster. |
| `triggermob` | Mythic mob ID of the trigger entity. |
| `originworld` | World name of the event's skill origin. |
| `eventcancelled` | Observed cancellation state, `true` or `false`. Events without cancellation state count as uncancelled. |

Entity filters accept Bukkit names such as `ZOMBIE`, namespaced types such as `minecraft:zombie`, and comma-separated lists. For entity types, `*` matches any present entity. Mythic mob IDs and world names also accept comma-separated lists. An omitted filter accepts any value. Event-backed compound trigger steps accept these parameters as well.

```yaml
Skills:
- message{m="A player hit the dummy."} @self ~onDamaged{mob=TrainingDummy;originworld=arena;triggerentity=PLAYER;damager=PLAYER;weapon=STICK}
- message{m="Workshop slot clicked."} @self ~onInventoryClick{menu=Workshop;rawslot=2;casterentity=PLAYER;cursor=AIR}
```

Placed on a **native MythicMobs mob skill line**, use the [`bukkittrigger` condition](Skills-Conditions-bukkittrigger) to combine these filters with its registered trigger. This uses the standard MythicMobs inline condition syntax and works with an unmodified MythicMobs install.
