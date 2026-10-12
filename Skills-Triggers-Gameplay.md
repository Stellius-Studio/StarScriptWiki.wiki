# Cancellable Gameplay Triggers

These 60 triggers cover direct gameplay and use native cancellable events. They are available
in Free and Premium and do not require a Mythic addon. 34 support Paper and Spigot;
26 require Paper. Paper-only entries are not registered on Spigot.

Use `~onName{cancel=true}` on a `Skills:` line to prevent the matching event's action. The
trigger filters are checked first. Cancellation then happens immediately, before skill
conditions and before any `delay=`. A skill condition does not make `cancel=true` conditional.

For a conditional decision inside skills, use [cancelevent](https://wiki.mythiccraft.io/mythicmobs/skills/mechanics/cancelevent) while
the event is active, with `sync=true` and `delay=0`. A delayed skill body cannot veto an action
that has already finished. `ignorecancelled=true` skips events already cancelled when your
listener runs; the default is `false`. Later listeners can change the final cancellation state.
Use `priority=HIGH` or `HIGHEST` when appropriate; do not change events at `MONITOR`.

Cancellation prevents the particular operation described below. By default it does not refund earlier
actions such as throwing a potion, spending brewing fuel or feeding an animal. Follow each
entry for its full cancellation rules, filters, variables and examples.

For covered partial vetoes, opt in to [state restoration](Skills-Triggers-Restoration) with
`restore=true`. The supported plans recover cancelled piston pulls, vault key use, note tuning
and animal feeding after checking the final cancellation state and captured native state.

The trigger names and direct native event stages were checked against the supplied MythicMobs, MythicRPG, MythicCrucible and MythicEnchants sources. Related gameplay can still invoke provider hooks at other stages.

## Inventory, Cooking and Recipe Selection

| Trigger | Platform | What cancellation prevents |
| --- | --- | --- |
| [inventoryDrag](Skills-Triggers-inventoryDrag) | Paper and Spigot | The proposed slot changes in an inventory drag. |
| [brew](Skills-Triggers-brew) | Paper and Spigot | Applying brew results and consuming the ingredient at completion; earlier fuel use remains. |
| [brewingFuel](Skills-Triggers-brewingFuel) | Paper and Spigot | Adding brewing fuel power and consuming the fuel item. |
| [furnaceBurn](Skills-Triggers-furnaceBurn) | Paper and Spigot | Starting a new fuel burn and consuming its fuel item. |
| [blockCook](Skills-Triggers-blockCook) | Paper and Spigot | Committing a furnace or campfire cooking result. |
| [tradeSelect](Skills-Triggers-tradeSelect) | Paper and Spigot | Processing a merchant sidebar selection and its ingredient autofill. |
| [recipeBookClick](Skills-Triggers-recipeBookClick) | Paper | Placing ingredients for a recipe-book request. |
| [stonecutterSelect](Skills-Triggers-stonecutterSelect) | Paper | Preparing the selected stonecutter result; the previous selection index is not restored. |
| [loomPatternSelect](Skills-Triggers-loomPatternSelect) | Paper | Applying the selected loom pattern and preparing its result. |

## Player and Entity Interactions

| Trigger | Platform | What cancellation prevents |
| --- | --- | --- |
| [lecternInsertBook](Skills-Triggers-lecternInsertBook) | Paper | Inserting the book into an empty lectern. |
| [lecternTakeBook](Skills-Triggers-lecternTakeBook) | Paper and Spigot | Taking the lectern's book through its menu. |
| [lecternPageChange](Skills-Triggers-lecternPageChange) | Paper | Applying a requested lectern page change. |
| [flowerPotManipulate](Skills-Triggers-flowerPotManipulate) | Paper | Inserting or extracting a pot's contents and transferring the item. |
| [pickupExperience](Skills-Triggers-pickupExperience) | Paper | Picking up an experience orb. |
| [spawnSet](Skills-Triggers-spawnSet) | Paper | Changing or clearing the personal respawn point. |
| [signOpen](Skills-Triggers-signOpen) | Paper | Opening the sign editor; a newly placed sign stays placed. |
| [shieldDisable](Skills-Triggers-shieldDisable) | Paper | Disabling the shield and starting its disable cooldown. |
| [entityName](Skills-Triggers-entityName) | Paper | Naming an entity. |
| [itemCooldown](Skills-Triggers-itemCooldown) | Paper | Applying an item cooldown-group update. |
| [equipSwap](Skills-Triggers-equipSwap) | Paper | The native equipment-slot swap action. |
| [attackAttempt](Skills-Triggers-attackAttempt) | Paper | The player's attack attempt, including its attack sounds. |
| [shearBlock](Skills-Triggers-shearBlock) | Paper | Shearing a block and producing that action's drops. |
| [armorStandManipulate](Skills-Triggers-armorStandManipulate) | Paper and Spigot | Exchanging equipment with an armor stand. |
| [beaconEffectSelect](Skills-Triggers-beaconEffectSelect) | Paper | Saving beacon effects and consuming the payment item. |
| [itemFrameChange](Skills-Triggers-itemFrameChange) | Paper | Prevents the item placement, rotation or removal. It does not undo the earlier damage/interaction event or protect an empty frame from destruction. |
| [pickBlock](Skills-Triggers-pickBlock) | Paper | Prevents this middle-click block pick from selecting a slot, moving an existing inventory item, or creating a creative-mode item; the block is unchanged. |
| [pickEntity](Skills-Triggers-pickEntity) | Paper | Prevents this middle-click entity pick from selecting a slot, moving an existing inventory item, or creating a creative-mode item; the entity is unchanged. |
| [spectateStart](Skills-Triggers-spectateStart) | Paper | Restores the previous camera and prevents the associated native camera teleport and packet. Direct target changes use start without a separate stop. |
| [spectateStop](Skills-Triggers-spectateStop) | Paper | Restores the previous camera and prevents this return to the player's own camera and its associated teleport and packet. |
| [entityPlace](Skills-Triggers-entityPlace) | Paper and Spigot | Prevents the proposed armor stand, boat, minecart or end crystal from being added and prevents its placement item from being consumed. |

## Mobs, Potions and World Interactions

| Trigger | Platform | What cancellation prevents |
| --- | --- | --- |
| [areaEffectApply](Skills-Triggers-areaEffectApply) | Paper and Spigot | Applying an area-effect cloud's effects to its proposed victims. |
| [airChange](Skills-Triggers-airChange) | Paper and Spigot | Updating remaining air. |
| [exhaustion](Skills-Triggers-exhaustion) | Paper and Spigot | Adding hunger exhaustion; enchantment-caused exhaustion is excluded. |
| [loveMode](Skills-Triggers-loveMode) | Paper and Spigot | Entering breeding love mode; the feeding item is still consumed. |
| [entityTransform](Skills-Triggers-entityTransform) | Paper and Spigot | Replacing an entity; death-linked transformations do not revive the original entity. |
| [itemMerge](Skills-Triggers-itemMerge) | Paper and Spigot | Merging dropped item entities into one stack. |
| [tntPrime](Skills-Triggers-tntPrime) | Paper and Spigot | Priming a TNT block; a separately broken block is not restored. |
| [cauldronLevelChange](Skills-Triggers-cauldronLevelChange) | Paper and Spigot | Changing the cauldron and the native interaction tied to that change. |
| [loadCrossbow](Skills-Triggers-loadCrossbow) | Paper | Loading a crossbow and consuming the loading ammunition. |
| [entitySit](Skills-Triggers-entitySit) | Paper | Changing an entity's sitting state. |
| [entityDye](Skills-Triggers-entityDye) | Paper | Dyeing sheep wool or a pet's collar and consuming its dye. |
| [piglinBarter](Skills-Triggers-piglinBarter) | Paper and Spigot | Producing piglin barter rewards; the offered gold is already consumed. |
| [lingeringPotionSplash](Skills-Triggers-lingeringPotionSplash) | Paper and Spigot | Creating the lingering potion's area-effect cloud. |
| [targetHit](Skills-Triggers-targetHit) | Paper | Emitting a new target-block redstone signal and granting target-hit credit. |
| [blockGrow](Skills-Triggers-blockGrow) | Paper and Spigot | Applying a crop or plant growth state. |
| [blockFade](Skills-Triggers-blockFade) | Paper and Spigot | Applying a fading, melting or decaying block state. |
| [blockLootDispense](Skills-Triggers-blockLootDispense) | Paper and Spigot | Prevents vault unlock/reward registration or the current trial-spawner reward ejection. Vault keys and their use statistic are already consumed/applied; cancellation does not refund them. |
| [beaconEffect](Skills-Triggers-beaconEffect) | Paper | Prevents one beacon application to one player. Does not remove an existing effect or alter saved beacon settings; later refreshes and other recipients remain possible. |
| [notePlay](Skills-Triggers-notePlay) | Paper and Spigot | Prevents this note playback. Paper checks before note particles/sound; does not undo prior tuning, statistics or powered-state changes. |
| [vaultDisplayItem](Skills-Triggers-vaultDisplayItem) | Paper and Spigot | Prevents this preview replacement and preserves the previous display. Does not cancel unlocking or reward dispensing; future preview cycles can retry. |
| [itemDespawn](Skills-Triggers-itemDespawn) | Paper and Spigot | Prevents this timed despawn; current native server resets despawn age. Does not protect from pickup, merging or damage, and does not promise an exact extra five minutes. |
| [explosionPrime](Skills-Triggers-explosionPrime) | Paper and Spigot | Prevents the entity detonation before native explosion damage/block destruction. Cancelled creepers reset ignition/swell; expired primed TNT is still removed, with no refund. |
| [blockBurn](Skills-Triggers-blockBurn) | Paper and Spigot | Cancellation prevents this fire attempt from replacing or removing the burned block. It does not extinguish nearby fire or stop later burn attempts. |
| [blockSpread](Skills-Triggers-blockSpread) | Paper and Spigot | Cancellation prevents this proposed destination-state change. It does not remove the source block, refund a consumed item or stop future spread attempts. Formation and crop-age growth have separate triggers. |
| [blockForm](Skills-Triggers-blockForm) | Paper and Spigot | Cancellation prevents this proposed formed state from being applied. It does not undo the action that caused formation, such as placing neighboring water, or stop future formation attempts. |
| [blockFromTo](Skills-Triggers-blockFromTo) | Paper and Spigot | Cancellation prevents this specific movement into its destination. It does not remove the source liquid or stop unrelated flow attempts. A fluid changing its own level is a separate operation. |
| [pistonExtend](Skills-Triggers-pistonExtend) | Paper and Spigot | Cancellation prevents this proposed extension and its affected block movements. It does not remove the power source or stop later extension attempts. |
| [pistonRetract](Skills-Triggers-pistonRetract) | Paper and Spigot | Cancellation vetoes the proposed carried-block movement, such as a sticky piston pulling a block. The piston base or head can already have started retracting when this event fires; cancellation does not roll back those earlier steps or guarantee that the piston stays extended. An empty affected list has no carried-block movement to veto. |
| [spongeAbsorb](Skills-Triggers-spongeAbsorb) | Paper and Spigot | Cancellation prevents this absorption batch from removing water and prevents the dry sponge becoming wet for that attempt. It does not undo sponge placement, refund its item or stop later absorption attempts. |
| [moistureChange](Skills-Triggers-moistureChange) | Paper and Spigot | Cancellation keeps the current moisture for this attempt. It does not prevent trampling, farmland turning to dirt or future moisture attempts; those are separate actions. |

## Examples

Block dragging into a chest and growing wheat on either platform:

```yaml
GameplayRules:
  Skills:
  - message{m="<red>Dragging items into this chest is disabled."} @self ~onInventoryDrag{type=CHEST;top=true;cancel=true}
  - sound{s=block.note_block.bass} @origin ~onBlockGrow{block=WHEAT;cancel=true}
```

On Paper, reject a crossbow loading attempt:

```yaml
CrossbowRule:
  Skills:
  - message{m="<red>Crossbows cannot be loaded here."} @self ~onLoadCrossbow{cancel=true}
```

## Configuration

These hooks use the existing `Inventory`, `Interaction`, `Player`, `Entity` and `World`
trigger categories. They are enabled by default. Disable a category or an individual name
under `Triggers:` in `config.yml`, then reload:

```yaml
Triggers:
  Inventory:
    inventoryDrag: false
  Entity:
    loadCrossbow: false
```

See [Scripts](Skills-Scripts#universal-trigger-token-options) for shared token options,
[Triggers](Skills-Triggers) for the full catalog, and [Paper and Spigot](Paper-and-Spigot)
for platform differences.
