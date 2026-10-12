# Restoring State After a Veto

Use `restore=true` with a cancellable trigger when you also want to recover an earlier native state change covered by that trigger's restoration plan. It is optional and defaults to `false`.

```yaml
GameplayVetoes:
  Skills:
  - effect:particles{particle=SMOKE;amount=4} @origin ~onPistonRetract{cancel=true;restore=true}
  - effect:particles{particle=SMOKE;amount=4} @origin ~onBlockLootDispense{block=VAULT;cancel=true;restore=true}
  - effect:particles{particle=SMOKE;amount=4} @origin ~onNotePlay{cancel=true;restore=true}
  - message{m="<red>Breeding is disabled here."} @self ~onLoveMode{cancel=true;restore=true}
```

## Supported Restoration Plans

| Trigger | What `restore=true` recovers |
| --- | --- |
| [pistonRetract](Skills-Triggers-pistonRetract) | The earlier settled sticky-piston base and head state when a cancelled pull has already begun replacing them. The carried blocks stay unmoved. |
| [blockLootDispense](Skills-Triggers-blockLootDispense) | The exact consumed vault keys in the captured hand slot, including their item data. The captured key-use statistic is reset only if its value has increased exactly once. Trial-spawner rewards have no vault key to refund. |
| [notePlay](Skills-Triggers-notePlay) | A single pitch increment from a captured player right-click when the block still matches that action. Its tuning statistic has a separate exact-increment guard. Redstone playback has no captured player tuning change to restore. |
| [loveMode](Skills-Triggers-loveMode) | One consumed feeding item in the captured hand slot when the animal's love-mode entry is cancelled. Creative-mode feeding, item replacements and items with a use-remainder are not refunded. |

Other native vetoes keep their documented cancellation behavior. This option does not provide a general rollback of earlier actions, advancement progress, packets, other plugins' skill effects or arbitrary inventory changes.

## Timing and Guards

The trigger's normal `cancel=true` decision remains immediate, after its filters match and before skill conditions or a skill-body delay. A synchronous `cancelevent` can also supply the cancellation decision. Restoration checks the source event on the next tick and runs only if it is still cancelled; a later listener that clears cancellation prevents restoration.

Vault, note and feeding plans require the corresponding native player interaction to be captured before the change. Direct calls from another plugin may not supply that precursor. Missing or ambiguous captures are skipped.

Restoration checks the captured player, hand slot, item data and block or entity identity as applicable. It skips a plan when the player leaves, the chunk unloads, another action changes the relevant state, or scripts are unloaded or rebound before recovery. Multiple matching bindings for the same event share one recovery request.

Piston recovery uses a capability-checked native adapter to suppress placement physics and moving-block-entity side effects. It does not notify neighbors or queue another pull itself. Unsupported pull states leave the earlier state untouched; adapter capability, capture and write failures warn once. Later ordinary neighbor updates can still operate the piston.

Statistics are restored only when the current counter is exactly the captured value plus one. Further increments are preserved.

## Skill Variables

With `restore=true`, these variables describe the restoration request during the script callback:

| Variable | Meaning |
| --- | --- |
| `event-restore-supported` | Whether this native trigger has a restoration plan. |
| `event-restore-captured` | Whether the required state was captured for this event. This does not guarantee that the final cancellation and state checks will still pass next tick. |

## See Also

- [Cancellable gameplay triggers](Skills-Triggers-Gameplay)
- [Trigger token options](Skills-Scripts#universal-trigger-token-options)
