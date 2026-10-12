## Description

Fires before a trial-chamber vault updates the item displayed inside it. Native source: [VaultDisplayItemEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/VaultDisplayItemEvent.html).

Available on **Paper and Spigot**. This periodic preview change has no player actor. The virtual caster, origin and location target are at the vault. The displayed item is not a promised reward; unlocking and reward loot use [blockLootDispense](Skills-Triggers-blockLootDispense).

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the vault block with the standard block matcher. | any |
| item | Proposed displayed material names, comma separated. `AIR` matches an empty display. | any |
| hasItem | Match whether the proposed display contains a non-air item. | any |
| cancel | Cancel immediately when the trigger filters match. | false |
| restore | Shared option. This preview callback has no earlier-mutation restorer; native cancellation already preserves its previous display. | false |

The trigger belongs to `World`. Use `Triggers.World` or its `vaultDisplayItem` entry to enable or disable it. See [Triggers](Skills-Triggers) for shared options.

**Cancellation:** Prevents this preview replacement, keeping the previously displayed item. It does not cancel vault unlocking, consume/refund keys, or change reward loot. A later preview cycle can try again.

`cancel=true` acts synchronously after trigger filters, before skill conditions and before `delay=`. A delayed body cannot veto a completed update. For a conditional veto, use inline `cancelevent` with `sync=true`, `delay=0`. Later listeners can change the final cancellation state.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block / event-block-object` | Vault material and native block object. |
| `event-block-present` | `true`; this callback supplies the vault location. |
| `event-block-world / event-block-x / event-block-y / event-block-z / event-block-location-object` | Block coordinates and independent location snapshot. |
| `event-player-present` | `false`; no opening player is supplied by this preview callback. |
| `event-item-present` | Whether the proposed preview contains a non-air item. |
| `event-item / event-item-amount` | Proposed display material and reported stack amount; `AIR`/`0` when the item value is `null`. |
| `event-item-object` | Independent proposed-item snapshot when non-air. Editing the snapshot does not change the vault display or rewards. |
| `event-restore-supported / event-restore-captured` | Present with `restore=true`; both are `false` for this callback. |

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=3} @origin ~onVaultDisplayItem{item=DIAMOND;cancel=true}
```

## See Also

- [blockLootDispense](Skills-Triggers-blockLootDispense)
- [Triggers](Skills-Triggers)
