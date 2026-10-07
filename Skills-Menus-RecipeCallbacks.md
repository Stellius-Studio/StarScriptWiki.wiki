## Description

Functional GUI recipes use one `Conditions` field for live checks. Conditions are evaluated
against the viewer when selecting a recipe and again immediately before completion.
Visible offers refresh every second, so a condition can become true or false without
reopening the menu. Timed recipes also check while working. A rejected completion spends
no completion ingredients or XP. Fuel already burned while a station was working is not refunded.

These fields work on recipes in Anvil, Workbench, Smithing, Loom, Cartography, Grindstone,
Stonecutter, Furnace, Brewing and Station regions. Enchanting uses them on its group,
alongside `ItemRule` and `ReagentRule`.

## Fields

| Field | Description | Default |
|-------|-------------|---------|
| `Id` | Recipe identifier exposed to callbacks. Set it explicitly when another skill uses the ID. | Generated from the recipe configuration |
| `Conditions` | Ordinary Mythic conditions. All must pass for this viewer. | No additional conditions |
| `OnPreview` | Named metaskill, or list of names, called when an available recipe's input/output preview changes. | None |
| `OnSuccess` | Named metaskill, or list of names, called after each completed craft, repair or enchant. | None |
| `OnFailure` | Named metaskill, or list of names, called for rejected attempts associated with a recipe. | None |

Callbacks run on the next server tick with the viewer as caster and default target. Use
`OnSuccess` for completion rewards. A click, preview, or starting a timer does not count as
completion. Shift crafting can produce multiple success callbacks, one per completed step.
Unknown inputs with no matching recipe have no recipe callback to invoke.

MythicEnchants still generates and applies enchanting offers through its API. StarScript
checks conditions before applying an offer and runs its item edits and success callback
after the provider succeeds. Existing Station recipe/component `Skills` remain supported;
they can still edit `var:station-output` before placement.

Player conditions require a viewer. A conditioned background station cannot complete with
no viewer; recipes without conditions retain their background behavior. Shared stations use
the current canonical viewer for timed production. Use personal regions for player-owned work.

## Callback variables

| Variable | Value |
|----------|-------|
| `<skill.var.recipe-id>` | Configured recipe ID. |
| `<skill.var.recipe-menu>` | Menu script name. |
| `<skill.var.recipe-region>` | Region identifier. |
| `<skill.var.recipe-stage>` | `PREVIEW`, `SUCCESS`, or `FAILURE`. |
| `<skill.var.recipe-reason>` | For example `READY`, `SUCCESS`, `CONDITIONS`, `INVALID_CONDITION`, `INSUFFICIENT_LEVELS`, `FULL_INVENTORY`, `OUTPUT_FULL`, or `PROVIDER_REJECTED`. |
| `<skill.var.recipe-paid-items>` | Item quantities removed from completion input slots. In-place repair/enchantment retains the primary item. |
| `<skill.var.recipe-paid-levels>` | Levels removed at completion. |
| `<skill.var.recipe-paid-durability>` | Remaining durability spent from retained completion inputs. |
| `var:recipe-input` | First input snapshot as an item variable. |
| `var:recipe-input-0`, `var:recipe-input-1`, ... | Nonempty input snapshots, in input-slot order. |
| `var:recipe-output` | First result snapshot as an item variable. For enchanting previews this is an offer icon. |

`recipe-inputs` and `recipe-outputs` also contain item snapshot arrays for extension/API
consumers. Snapshots are copies; editing one does not edit the inventory. Fuel charged at
ignition is separate from the completion cost counters. Preview/failure counters are zero.
Java addons can listen for `MenuRecipeEvent` for the same stage, snapshots and paid costs.

## Example

```yaml
Anvil:
  Groups:
  - Input: I
    Combine: C
    Result: R
    Recipes:
    - Id: miner-repair
      Input: 'Crucible:MinerPick{meta.durability=0-10}'
      Combine: 'Nexo:repair_hammer{consume=false;meta=durability{SUB=10}}'
      Repair: 150-200
      Cost: 1
      Conditions:
      - hasstorage{key=forge_unlocked;value=true} true
      OnSuccess: MinerRepairComplete
      OnFailure: MinerRepairFailed
```

Define the named metaskills in MythicMobs' `Skills` folder:

```yaml
MinerRepairComplete:
  Skills:
  - incrementstorage{key=completed_repairs;amount=1}
  - message{m="<green>Repaired! Spent <skill.var.recipe-paid-levels> level(s)."} @self
MinerRepairFailed:
  Skills:
  - |-
    message{m="<red>Repair blocked: <skill.var.recipe-reason>"} @self
```

See the installable [Stellius Forge example](Examples-StelliusForge) for a complete menu,
items, enchanting integration, completion rewards and persistent deliveries.
