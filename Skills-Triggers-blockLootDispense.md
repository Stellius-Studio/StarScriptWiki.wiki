## Description

Fires before a vault unlocks with its proposed reward loot, or before a trial spawner ejects a reward batch. Native source: [BlockDispenseLootEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockDispenseLootEvent.html).

Available on **Paper and Spigot**. This is a block loot-table reward operation. Inventory dispensers use [dispense](Skills-Triggers-dispense).

For a vault, the opening player is the caster, trigger entity and default entity target; the origin and location target are at the vault. Trial-spawner rewards have no player actor and use a virtual caster at the block.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the reward block with the standard block matcher. | any |
| item / loot | Material names, comma separated. Match when at least one proposed stack has that material; selects the whole reward batch. | any |
| player | Match whether an opening player is supplied, `true` or `false`. | any |
| cancel | Cancel immediately when the trigger filters match. | false |
| restore | Request guarded next-tick restoration of a matched vault key-use precursor when the native event finishes cancelled. | false |

The trigger belongs to `World`. Use `Triggers.World` or its `blockLootDispense` entry to enable or disable it. See [Triggers](Skills-Triggers) for shared options.

**Cancellation:** Prevents the vault unlock/reward registration or the current trial-spawner reward ejection. The vault has already consumed its key and awarded the key-use statistic before this event, so cancellation does not refund the key. It does not undo the completed trial challenge.

With `restore=true`, a captured vault interaction can restore the original held stack and the key-use statistic. Capture requires the same player, vault, hand and tick, exact configured key quantity, and native vault block-entity identity. Restoration runs next tick only while the original slot, selected hand, expected decremented item/metadata, vault state and key configuration still match. A changed inventory/block, offline/dead player, reload, or final uncancellation leaves later state alone. The statistic is restored only if it is still exactly one above the captured value.

Trial-spawner callbacks, missing or ambiguous precursors, and vault APIs that do not expose the required key configuration/identity cannot capture this restoration. `restore` does not provide an advancement or arbitrary listener rollback.

`cancel=true` applies synchronously after trigger filters, before skill conditions and before `delay=`. A delayed skill body cannot veto this operation later. For a conditional veto inside the skill, use `cancelevent` during `sync=true`, `delay=0`. Later listeners can change the final cancellation state.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block / event-block-object` | Reward block material and native block object. |
| `event-block-present` | `true`; this callback supplies a reward block location. |
| `event-block-world / event-block-x / event-block-y / event-block-z / event-block-location-object` | Block coordinates and independent location snapshot. |
| `event-player-present` | Whether the event supplies an opening player. |
| `event-player / event-player-uuid / event-player-object` | Opening player name, UUID and object, when supplied. |
| `event-loot-stacks / event-loot-amount` | Proposed non-air stack count and total item amount. These are not completed rewards. |
| `event-loot-items` | Snapshot list of independent proposed item stacks. Editing these copies does not replace the native loot. |
| `event-restore-supported` | Present with `restore=true`; `true` means this native trigger stage has a restoration handler. |
| `event-restore-captured` | Present with `restore=true`; whether an attributable precursor produced a guarded restoration request. It does not mean restoration has completed. |

The portable trigger uses the common block/player/loot API. It does not expose a loot-table getter that is absent from Spigot 1.21.11.

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=6} @origin ~onBlockLootDispense{block=VAULT;item=DIAMOND;restore=true;cancel=true}
```

## See Also

- [vaultDisplayItem](Skills-Triggers-vaultDisplayItem)
- [Triggers](Skills-Triggers)
