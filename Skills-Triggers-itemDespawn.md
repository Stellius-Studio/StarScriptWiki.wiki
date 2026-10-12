## Description

Fires before a dropped item entity is removed because its native despawn age has expired. Native source: [ItemDespawnEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/ItemDespawnEvent.html).

Available on **Paper and Spigot**. The dropped item entity is the caster, trigger entity and default entity target. The origin is its despawn location. This does not cover pickup, merging, destruction or arbitrary entity removal.

## Config

| Attribute | Description | Default |
|---|---|---|
| item | Dropped item material names, comma separated. | any |
| minAmount / maxAmount | Inclusive stack-amount bounds. | any |
| cancel | Cancel immediately when the trigger filters match. | false |
| restore | Shared option. This callback has no separate earlier-mutation restorer; its native veto already keeps the item. | false |

The trigger belongs to `Entity`. Use `Triggers.Entity` or its `itemDespawn` entry to enable or disable it. See [Triggers](Skills-Triggers) for shared options.

**Cancellation:** Keeps this item entity from this timed despawn. The current native server resets its despawn age and permits a future attempt. Do not assume an exact extra five minutes: server configuration and item-specific despawn settings can change the interval. Cancellation does not prevent later pickup, merging or damage.

`cancel=true` applies synchronously after trigger filters, before skill conditions and before `delay=`. A delayed body cannot veto despawning later. For a conditional veto, use `cancelevent` inline with `sync=true`, `delay=0`. The entity may already be removed when a delayed body executes; use the item snapshot for the recorded stack. Later listeners can change the final cancellation state.

## Skill Variables

| Variable | Description |
|---|---|
| `event-entity / event-entity-uuid / event-entity-object` | Item entity type, UUID and native entity object. |
| `event-item / event-item-amount` | Material and amount before timed removal. |
| `event-item-object` | Independent item-stack snapshot. Editing it does not change the item entity. |
| `event-ticks-lived` | Entity lifetime in ticks. This is not the native despawn-age counter or remaining lifetime. |
| `event-restore-supported / event-restore-captured` | Present with `restore=true`; both are `false` for this callback. |

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=3} @origin ~onItemDespawn{item=DIAMOND;cancel=true}
```

## See Also

- [itemMerge](Skills-Triggers-itemMerge)
- [itemPickup](Skills-Triggers-itemPickup)
- [Triggers](Skills-Triggers)
