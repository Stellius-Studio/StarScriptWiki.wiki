## Introduction
Scripts react to events via `~onX{config}` tokens on a `Skills:` line: StarScript's own
trigger catalog (below) covers gaps in Skript-style event coverage; on top of that, scripts can
ALSO react to any MythicMobs-native trigger directly by using MM's own trigger name as the token
(e.g. `~onDamaged` or `~onEnterCombat`) when the provider publishes the native trigger event.
[MythicRPG](Integrations-MythicRPG) also supports its direct native trigger dispatch, including
spell casting, parties, friends, talents and waystones. Use `~onRpgName` to select RPG's native
scope when its name overlaps an existing script trigger.

Multiple `Skills:` lines sharing the same trigger token fire together on that event. A line with
no trigger token runs on every event this script is bound to.

Many triggers work on both Paper and Spigot. Some require a Paper-only event, and some shared
triggers differ in timing, cancellation or filters. See [Paper and Spigot: triggers](Paper-and-Spigot#trigger-differences),
especially before using observed changes or merchant clicks to cancel actions or award rewards.

## Item amounts

`<skill.var.event-amount>` gives the item count captured when an item trigger fires.
For a partial pickup it gives the number that can be picked up. An empty inventory slot or
interaction hand reports `0`.

| Trigger | Count |
| --- | --- |
| [`itemPickup`](Skills-Triggers-itemPickup), [`itemDrop`](Skills-Triggers-itemDrop) | Pickup amount or dropped stack size. |
| [`inventoryClick`](Skills-Triggers-inventoryClick), [`inventoryDrag`](Skills-Triggers-inventoryDrag) | Clicked stack size or the cursor stack size before dragging. |
| [`interact`](Skills-Triggers-interact), [`interactEntity`](Skills-Triggers-interactEntity), [`itemHeld`](Skills-Triggers-itemHeld) | Stack size in the hand used for the interaction or the newly selected hotbar slot. |
| [`craft`](Skills-Triggers-craft), [`smelt`](Skills-Triggers-smelt), [`anvilPrepare`](Skills-Triggers-anvilPrepare), [`trade`](Skills-Triggers-trade) | Size of the result stack supplied to the event. |
| [`acquisition`](Skills-Triggers-acquisition), [`furnaceExtract`](Skills-Triggers-furnaceExtract) | Acquisition or extraction count. When acquisition throttling is on, the count is summed across the batch. |

`itemMend` uses `event-amount` for the amount repaired. Use [`triggeritem`](Skills-Conditions-triggeritem)
to filter item events by material, item ID, tag, or wildcard pattern.

## WorldEdit and FAWE selections

These triggers observe session geometry on the server thread. Initial state is
a silent baseline; multiple edits between polls coalesce.

| Trigger | Description |
| --- | --- |
| [`worldeditSelection`](Skills-Triggers-worldeditSelection) | Observes changes from wand use, commands or plugin APIs. |
| [`worldeditSelectionComplete`](Skills-Triggers-worldeditSelectionComplete) | Fires on an observed change resulting in a complete selection. |
| [`worldeditSelectionClear`](Skills-Triggers-worldeditSelectionClear) | Fires when selection points are cleared. |

Matching `faweSelection`, `faweSelectionComplete` and `faweSelectionClear`
aliases are available. See [live mapping](Skills-Mechanics-showselection).

## Session
| Trigger | Description |
|---------|-------------|
| [`join`](Skills-Triggers-join) | fires when a player joins the server. |
| [`playerReady`](Skills-Triggers-playerReady) | fires once the player's client has actually finished loading in (needs PacketEvents): a real replacement for guessing an `~onJoin` delay=. |
| [`quit`](Skills-Triggers-quit) | fires when a player leaves the server. |
| [`respawn`](Skills-Triggers-respawn) | fires when a player respawns. |
| [`worldChange`](Skills-Triggers-worldChange) | fires when a player changes worlds. |
| [`gamemodeChange`](Skills-Triggers-gamemodeChange) | fires when a player's game mode changes. |


## Player
| Trigger | Description |
|---------|-------------|
| [`connect`](Skills-Triggers-connect) | initial configuration on Paper or login on Spigot; exposes connection identity variables. |
| [`kick`](Skills-Triggers-kick) | fires when a player is kicked. |
| [`localeChange`](Skills-Triggers-localeChange) | fires when a player's locale or language changes. |
| [`bedEnter`](Skills-Triggers-bedEnter) | fires when a player enters a bed. |
| [`bedLeave`](Skills-Triggers-bedLeave) | fires when a player leaves a bed. |
| [`deepSleep`](Skills-Triggers-deepSleep) | fires when a player reaches deep sleep state. |
| [`flightToggle`](Skills-Triggers-flightToggle) | fires when a player toggles flight state. |
| [`jump`](Skills-Triggers-jump) | fires when a player jumps. |
| [`armSwing`](Skills-Triggers-armSwing) | fires when a player swings their arm. |
| [`riptide`](Skills-Triggers-riptide) | fires when a player uses riptide. |
| [`elytraBoost`](Skills-Triggers-elytraBoost) | fires when a player boosts with a firework while gliding. |
| [`swapHands`](Skills-Triggers-swapHands) | fires when a player swaps main-hand and off-hand items. |
| [`itemBreak`](Skills-Triggers-itemBreak) | fires when a held or worn item breaks. |
| [`itemDamage`](Skills-Triggers-itemDamage) | fires when item durability changes from damage. |
| [`itemMend`](Skills-Triggers-itemMend) | fires when an item is mended. |
| [`eggThrow`](Skills-Triggers-eggThrow) | fires when a player throws an egg. |
| [`bookEdit`](Skills-Triggers-bookEdit) | fires when a player edits or signs a writable book. |
| [`harvestBlock`](Skills-Triggers-harvestBlock) | fires when a player harvests a crop-like block. |
| [`armorChange`](Skills-Triggers-armorChange) | fires when a player's armor slot changes. |
| [`stopUsingItem`](Skills-Triggers-stopUsingItem) | fires when a player stops using a charged or consumable item. |
| [`readyArrow`](Skills-Triggers-readyArrow) | native arrow selection on Paper; observes bow-use start on Spigot. |
| [`pickupArrow`](Skills-Triggers-pickupArrow) | fires when a player picks up an arrow projectile. |
| [`trade`](Skills-Triggers-trade) | native trade event on Paper; merchant result-click attempt on Spigot. |
| [`resourcePack`](Skills-Triggers-resourcePack) | fires on the resource-pack status event. |
| [`foodChange`](Skills-Triggers-foodChange) | fires when a player's food level changes. |
| [`move`](Skills-Triggers-move) | fires when a player moves position. |
| [`pickupExperience`](Skills-Triggers-pickupExperience) | cancellable experience-orb pickup attempt. Paper only. |
| [`spawnSet`](Skills-Triggers-spawnSet) | cancellable change or removal of the personal respawn point. Paper only. |
| [`shieldDisable`](Skills-Triggers-shieldDisable) | cancellable shield-disable attempt. Paper only. |
| [`itemCooldown`](Skills-Triggers-itemCooldown) | cancellable item cooldown-group update. Paper only. |
| [`equipSwap`](Skills-Triggers-equipSwap) | cancellable native equipment-slot swap. Paper only. |
| [`spectateStart`](Skills-Triggers-spectateStart) | Restores the previous camera and prevents the associated native camera teleport and packet. Paper only. |
| [`spectateStop`](Skills-Triggers-spectateStop) | Restores the previous camera and prevents this return to the player's own camera and its associated teleport and packet. Paper only. |

## Chat & commands
| Trigger | Description |
|---------|-------------|
| [`chat`](Skills-Triggers-chat) | fires when a player sends a chat message. |
| [`command`](Skills-Triggers-command) | fires when a player runs a command. |


## Movement & interaction
| Trigger | Description |
|---------|-------------|
| [`interact`](Skills-Triggers-interact) | Fires when a player interacts with air, a block, or an entity. Optional click modes expose extra context. |
| [`npcInteract`](Skills-Triggers-npcInteract) | Fires on left and right clicks on MythicMobs NPCs and on Citizens NPCs when Citizens is installed. |
| [`interactEntity`](Skills-Triggers-interactEntity) | fires when a player interacts with an entity. |
| [`sneak`](Skills-Triggers-sneak) | fires when a player toggles sneak. |
| [`sprint`](Skills-Triggers-sprint) | fires when a player toggles sprint. |
| [`itemDrop`](Skills-Triggers-itemDrop) | fires when a player drops an item. |
| [`itemPickup`](Skills-Triggers-itemPickup) | fires when a player picks up an item. |
| [`itemConsume`](Skills-Triggers-itemConsume) | fires when a player consumes an item. |
| [`itemHeld`](Skills-Triggers-itemHeld) | fires when the selected hotbar slot changes. |
| [`fish`](Skills-Triggers-fish) | fires on fishing state changes and catches. |
| [`bucketFill`](Skills-Triggers-bucketFill) | fires when a bucket is filled. |
| [`bucketEmpty`](Skills-Triggers-bucketEmpty) | fires when a bucket is emptied. |
| [`acquisition`](Skills-Triggers-acquisition) | fires on every way a player can get a new item: pickup, craft, trade, fish, and more, all in one token. |
| [`lecternInsertBook`](Skills-Triggers-lecternInsertBook) | cancellable insertion into an empty lectern. Paper only. |
| [`lecternTakeBook`](Skills-Triggers-lecternTakeBook) | cancellable lectern take-book action. Paper and Spigot. |
| [`lecternPageChange`](Skills-Triggers-lecternPageChange) | cancellable lectern page-change request. Paper only. |
| [`flowerPotManipulate`](Skills-Triggers-flowerPotManipulate) | cancellable pot insertion or extraction. Paper only. |
| [`signOpen`](Skills-Triggers-signOpen) | cancellable sign-editor opening. Paper only. |
| [`entityName`](Skills-Triggers-entityName) | cancellable entity naming. Paper only. |
| [`attackAttempt`](Skills-Triggers-attackAttempt) | cancellable player attack attempt before damage processing. Paper only. |
| [`shearBlock`](Skills-Triggers-shearBlock) | cancellable block-shearing interaction. Paper only. |
| [`armorStandManipulate`](Skills-Triggers-armorStandManipulate) | cancellable armor-stand equipment exchange. Paper and Spigot. |
| [`beaconEffectSelect`](Skills-Triggers-beaconEffectSelect) | cancellable beacon settings and payment. Paper only. |
| [`itemFrameChange`](Skills-Triggers-itemFrameChange) | Prevents the item placement, rotation or removal. Paper only. |
| [`pickBlock`](Skills-Triggers-pickBlock) | Prevents this middle-click block pick from selecting a slot, moving an existing inventory item, or creating a creative-mode item; the block is unchanged. Paper only. |
| [`pickEntity`](Skills-Triggers-pickEntity) | Prevents this middle-click entity pick from selecting a slot, moving an existing inventory item, or creating a creative-mode item; the entity is unchanged. Paper only. |
| [`entityPlace`](Skills-Triggers-entityPlace) | Prevents the proposed armor stand, boat, minecart or end crystal from being added and prevents its placement item from being consumed. Paper and Spigot. |

## Entity & combat
| Trigger | Description |
|---------|-------------|
| [`kill`](Skills-Triggers-kill) | fires when the caster kills an entity. |
| [`entityKill`](Skills-Triggers-entityKill) | fires when any tracked entity kills another. |
| [`death`](Skills-Triggers-death) | fires when an entity or player dies. |
| [`damage`](Skills-Triggers-damage) | Fires when a player takes damage. |
| [`damaged`](Skills-Triggers-damaged) | Observes Mythic damage or Bukkit damage, depending on the binding and its filters. |
| [`damageByEntity`](Skills-Triggers-damageByEntity) | fires when the damage source is an entity. |
| [`attack`](Skills-Triggers-attack) | fires when an entity attacks another. |
| [`shoot`](Skills-Triggers-shoot) | fires when a projectile is launched. |
| [`shootBow`](Skills-Triggers-shootBow) | fires when a bow or crossbow shot occurs. |
| [`projectileHit`](Skills-Triggers-projectileHit) | fires when a projectile hits a block or entity. |
| [`heal`](Skills-Triggers-heal) | fires when an entity regains health. |
| [`combust`](Skills-Triggers-combust) | fires when an entity starts burning. |
| [`resurrect`](Skills-Triggers-resurrect) | fires when an entity is resurrected, totem-style. |
| [`targeted`](Skills-Triggers-targeted) | fires when an entity becomes a target. |
| [`tame`](Skills-Triggers-tame) | fires when a tameable entity is tamed. |
| [`breed`](Skills-Triggers-breed) | fires when entities breed. |
| [`glideToggle`](Skills-Triggers-glideToggle) | fires when an entity toggles gliding. |
| [`swimToggle`](Skills-Triggers-swimToggle) | fires when an entity toggles swimming. |
| [`leash`](Skills-Triggers-leash) | fires when an entity is leashed. |
| [`unleash`](Skills-Triggers-unleash) | fires when an entity is unleashed. |
| [`mount`](Skills-Triggers-mount) | fires when a mount relationship starts. |
| [`dismount`](Skills-Triggers-dismount) | fires when a rider dismounts. |
| [`entitySpawn`](Skills-Triggers-entitySpawn) | fires when an entity spawns. |
| [`totemSpawn`](Skills-Triggers-totemSpawn) | fires when a mob spawns via its Totem spawner option specifically. |
| [`breedSpawn`](Skills-Triggers-breedSpawn) | fires for the offspring when an entity spawns from breeding. |
| [`explode`](Skills-Triggers-explode) | fires on an entity or block explosion event. |
| [`lightning`](Skills-Triggers-lightning) | fires on a lightning strike event. |
| [`entityKnockback`](Skills-Triggers-entityKnockback) | fires when an entity receives knockback. |
| [`entityDropItem`](Skills-Triggers-entityDropItem) | fires when a non-player entity drops an item. |
| [`preSpawn`](Skills-Triggers-preSpawn) | fires before spawn finalization at the cancellation point. |
| [`spawnerSpawn`](Skills-Triggers-spawnerSpawn) | fires when a mob spawner spawns an entity. |
| [`damageByBlock`](Skills-Triggers-damageByBlock) | fires when the damage source is a block or environmental block cause. |
| [`entityTrackPlayer`](Skills-Triggers-entityTrackPlayer) | fires when the server starts tracking an entity for a player. |
| [`entityUntrackPlayer`](Skills-Triggers-entityUntrackPlayer) | fires when the server stops tracking an entity for a player. |
| [`areaEffectApply`](Skills-Triggers-areaEffectApply) | cancellable application of an area-effect cloud to its victims. Paper and Spigot. |
| [`airChange`](Skills-Triggers-airChange) | cancellable remaining-air update. Paper and Spigot. |
| [`exhaustion`](Skills-Triggers-exhaustion) | cancellable hunger exhaustion, excluding enchantment causes. Paper and Spigot. |
| [`loveMode`](Skills-Triggers-loveMode) | cancellable breeding love-mode entry. Paper and Spigot. |
| [`entityTransform`](Skills-Triggers-entityTransform) | cancellable entity conversion or replacement. Paper and Spigot. |
| [`itemMerge`](Skills-Triggers-itemMerge) | cancellable merging of dropped item entities. Paper and Spigot. |
| [`loadCrossbow`](Skills-Triggers-loadCrossbow) | cancellable crossbow loading. Paper only. |
| [`entitySit`](Skills-Triggers-entitySit) | cancellable sitting-state change. Paper only. |
| [`entityDye`](Skills-Triggers-entityDye) | cancellable wool or collar dyeing. Paper only. |
| [`piglinBarter`](Skills-Triggers-piglinBarter) | cancellable piglin barter rewards. Paper and Spigot. |
| [`lingeringPotionSplash`](Skills-Triggers-lingeringPotionSplash) | cancellable lingering potion cloud creation. Paper and Spigot. |
| [`itemDespawn`](Skills-Triggers-itemDespawn) | Prevents this timed despawn; current native server resets despawn age. Paper and Spigot. |
| [`explosionPrime`](Skills-Triggers-explosionPrime) | Prevents the entity detonation before native explosion damage/block destruction. Paper and Spigot. |

## Inventory / crafting / enchanting
| Trigger | Description |
|---------|-------------|
| [`inventoryOpen`](Skills-Triggers-inventoryOpen) | fires when an inventory GUI is opened, with optional menu/title/type filters and menu identity context. |
| [`inventoryClose`](Skills-Triggers-inventoryClose) | fires when an inventory GUI is closed, with optional menu/title/type filters and menu identity context. |
| [`inventoryClick`](Skills-Triggers-inventoryClick) | fires on inventory click actions. |
| [`craft`](Skills-Triggers-craft) | fires when a crafting result is crafted. |
| [`enchantItem`](Skills-Triggers-enchantItem) | fires when an item is enchanted at a table. |
| [`smelt`](Skills-Triggers-smelt) | fires when furnace-like smelting completes. |
| [`furnaceExtract`](Skills-Triggers-furnaceExtract) | fires when a player takes output from a furnace. |
| [`anvilPrepare`](Skills-Triggers-anvilPrepare) | fires when an anvil recomputes its result item. |
| [`inventoryDrag`](Skills-Triggers-inventoryDrag) | cancellable cursor drag across inventory slots. Paper and Spigot. |
| [`brew`](Skills-Triggers-brew) | cancellable brewing completion and ingredient consumption. Paper and Spigot. |
| [`brewingFuel`](Skills-Triggers-brewingFuel) | cancellable brewing fuel loading. Paper and Spigot. |
| [`furnaceBurn`](Skills-Triggers-furnaceBurn) | cancellable new furnace fuel burn. Paper and Spigot. |
| [`blockCook`](Skills-Triggers-blockCook) | cancellable furnace or campfire cooking completion. Paper and Spigot. |
| [`tradeSelect`](Skills-Triggers-tradeSelect) | cancellable merchant sidebar selection. Paper and Spigot. |
| [`recipeBookClick`](Skills-Triggers-recipeBookClick) | cancellable recipe-book ingredient placement. Paper only. |
| [`stonecutterSelect`](Skills-Triggers-stonecutterSelect) | cancellable stonecutter result preparation. Paper only. |
| [`loomPatternSelect`](Skills-Triggers-loomPatternSelect) | cancellable loom pattern selection. Paper only. |


## Blocks
| Trigger | Description |
|---------|-------------|
| [`blockBreak`](Skills-Triggers-blockBreak) | fires when a block is broken. |
| [`blockPlace`](Skills-Triggers-blockPlace) | fires when a block is placed. |
| [`signChange`](Skills-Triggers-signChange) | fires when sign text is changed. |


## Progression
| Trigger | Description |
|---------|-------------|
| [`levelChange`](Skills-Triggers-levelChange) | fires when a player's level changes. |
| [`expChange`](Skills-Triggers-expChange) | fires when a player's experience changes. |
| [`advancement`](Skills-Triggers-advancement) | fires when an advancement is granted or progressed. |
| [`portal`](Skills-Triggers-portal) | fires when an entity uses a portal. |
| [`teleport`](Skills-Triggers-teleport) | fires when an entity teleports. |
| [`statisticIncrement`](Skills-Triggers-statisticIncrement) | fires when a vanilla statistic increments. |


## World / blocks / server
| Trigger | Description |
|---------|-------------|
| [`blockDamage`](Skills-Triggers-blockDamage) | fires when a player starts or continues damaging a block. |
| [`blockDropItem`](Skills-Triggers-blockDropItem) | fires when a block drops item entities. |
| [`blockFertilize`](Skills-Triggers-blockFertilize) | fires when bonemeal or other fertilization grows blocks. |
| [`blockIgnite`](Skills-Triggers-blockIgnite) | fires when a block is ignited. |
| [`bucketEntity`](Skills-Triggers-bucketEntity) | fires when fish, axolotls, and similar entities are bucketed or unbucketed. |
| [`bellRing`](Skills-Triggers-bellRing) | fires when a bell rings. |
| [`dispense`](Skills-Triggers-dispense) | fires when a dispenser or dropper dispenses an item. |
| [`portalCreate`](Skills-Triggers-portalCreate) | fires when a portal structure is created. |
| [`worldSave`](Skills-Triggers-worldSave) | fires when a world save occurs. |
| [`worldUnload`](Skills-Triggers-worldUnload) | fires when a world unloads. |
| [`chunkLoad`](Skills-Triggers-chunkLoad) | fires when a chunk loads. |
| [`chunkUnload`](Skills-Triggers-chunkUnload) | fires when a chunk unloads. |
| [`leavesDecay`](Skills-Triggers-leavesDecay) | fires when leaves decay. |
| [`structureGrow`](Skills-Triggers-structureGrow) | fires when a sapling, mushroom, or similar structure grows. |
| [`vehicleEnter`](Skills-Triggers-vehicleEnter) | fires when an entity enters a vehicle. |
| [`vehicleExit`](Skills-Triggers-vehicleExit) | fires when an entity exits a vehicle. |
| [`vehicleDestroy`](Skills-Triggers-vehicleDestroy) | fires when a vehicle is destroyed. |
| [`consoleCommand`](Skills-Triggers-consoleCommand) | fires when the console executes a command. |
| [`broadcast`](Skills-Triggers-broadcast) | fires when a broadcast message event occurs. |
| [`weatherChange`](Skills-Triggers-weatherChange) | fires when weather changes. |
| [`worldLoad`](Skills-Triggers-worldLoad) | fires when a world loads. |
| [`reload`](Skills-Triggers-reload) | runs after MythicMobs or a selected Mythic addon reloads. |
| [`lootChestRoll`](Skills-Triggers-lootChestRoll) | fires when a `marklootchest` container rolls for the player opening it, with a live editable loot list. |
| [`lootGenerate`](Skills-Triggers-lootGenerate) | fires when a block/container loot table generates loot, with a live editable loot list. |
| [`lootTableGenerate`](Skills-Triggers-lootTableGenerate) | the same loot event, including source filtering and full replacement with override=true. |
| [`cauldronLevelChange`](Skills-Triggers-cauldronLevelChange) | cancellable cauldron level or contents change. Paper and Spigot. |
| [`targetHit`](Skills-Triggers-targetHit) | cancellable target-block hit signal and credit. Paper only. |
| [`tntPrime`](Skills-Triggers-tntPrime) | cancellable TNT-block priming. Paper and Spigot. |
| [`blockGrow`](Skills-Triggers-blockGrow) | cancellable crop or plant growth. Paper and Spigot. |
| [`blockFade`](Skills-Triggers-blockFade) | cancellable block fading, melting or decay. Paper and Spigot. |
| [`entityLootGenerate`](Skills-Triggers-entityLootGenerate) | fires when a non-MythicMobs entity dies, with a live editable drop list. |
| [`blockLootDispense`](Skills-Triggers-blockLootDispense) | Prevents vault unlock/reward registration or the current trial-spawner reward ejection. Paper and Spigot. |
| [`beaconEffect`](Skills-Triggers-beaconEffect) | Prevents one beacon application to one player. Paper only. |
| [`notePlay`](Skills-Triggers-notePlay) | Prevents this note playback. Paper and Spigot. |
| [`vaultDisplayItem`](Skills-Triggers-vaultDisplayItem) | Prevents this preview replacement and preserves the previous display. Paper and Spigot. |
| [`blockBurn`](Skills-Triggers-blockBurn) | Cancellation prevents this fire attempt from replacing or removing the burned block. Paper and Spigot. |
| [`blockSpread`](Skills-Triggers-blockSpread) | Cancellation prevents this proposed destination-state change. Paper and Spigot. |
| [`blockForm`](Skills-Triggers-blockForm) | Cancellation prevents the proposed formed state; inline bindings can use [setblockform](Skills-Mechanics-setblockform) for eligible water/lava generators. Paper and Spigot. |
| [`blockFromTo`](Skills-Triggers-blockFromTo) | Cancellation prevents this specific movement into its destination. Paper and Spigot. |
| [`pistonExtend`](Skills-Triggers-pistonExtend) | Cancellation prevents this proposed extension and its affected block movements. Paper and Spigot. |
| [`pistonRetract`](Skills-Triggers-pistonRetract) | Cancellation vetoes the proposed carried-block movement, such as a sticky piston pulling a block. Paper and Spigot. |
| [`spongeAbsorb`](Skills-Triggers-spongeAbsorb) | Cancellation prevents this absorption batch from removing water and prevents the dry sponge becoming wet for that attempt. Paper and Spigot. |
| [`moistureChange`](Skills-Triggers-moistureChange) | Cancellation keeps the current moisture for this attempt. Paper and Spigot. |

## Scheduled
These aren't Bukkit events; they're driven by StarScript's own scheduler.

| Trigger | Description |
|---------|-------------|
| [`serverStart`](Skills-Triggers-serverStart) | scheduler trigger at server startup lifecycle. |
| [`disable`](Skills-Triggers-disable) | fires once on an orderly shutdown / `/reload`, synchronously, before scripts unbind. |
| [`timer`](Skills-Triggers-timer) | fixed tick-count interval scheduling. |
| [`cron`](Skills-Triggers-cron) | wall-clock scheduling via a standard Unix 5-field cron expression. |
| [`serverStorageUpdate`](Skills-Triggers-serverStorageUpdate) | fires when a watched database row or file changes, including changes made by something other than StarScript. |
| [`redisSignal`](Skills-Triggers-redisSignal) | fires on Redis key notifications or Pub/Sub channel messages, with key, pattern and operation filters. |
| [`resourcePackResponse`](Skills-Triggers-resourcePackResponse) | fires on a resource-pack response packet, with the specific pack's id (needs PacketEvents). |
| [`biomeSwapped`](Skills-Triggers-biomeSwapped) | fires when `changebiome` actually mutates real world biome data, including a temporary change's rollback. |
| [`permissionUpdate`](Skills-Triggers-permissionUpdate) | fires whenever a player's effective permissions are recalculated (needs LuckPerms). |
| [`promote`](Skills-Triggers-promote) | fires when a player is promoted up a LuckPerms Track (needs LuckPerms). |
| [`demote`](Skills-Triggers-demote) | fires when a player is demoted down a LuckPerms Track (needs LuckPerms). |
| [`menuIconClick`](Skills-Triggers-menuIconClick) | fires when a player clicks an `Icons:`-defined button in any StarScript-opened `Menu:`. |
| [`consoleMessage`](Skills-Triggers-consoleMessage) | fires on every console/log line server-wide. Disabled by default; see the page for the config flag. |


## Persisted regions
| Trigger | Description |
|---------|-------------|
| [`regionEnter`](Skills-Triggers-regionEnter) | fires when an entity or player enters a persisted region. |
| [`regionExit`](Skills-Triggers-regionExit) | fires when an entity or player exits a persisted region. |


## Recipes
| Trigger | Description |
|---------|-------------|
| [`recipeDiscover`](Skills-Triggers-recipeDiscover) | fires when a player discovers a recipe. |
| [`crafterCraft`](Skills-Triggers-crafterCraft) | fires when a crafter block crafts a recipe output. |


## MythicCrucible

Requires MythicCrucible. See [MythicCrucible integration](Integrations-MythicCrucible) for filters,
event variables, item tokens, and API compatibility.

| Trigger | Description |
| --- | --- |
| [`crucibleCraft`](Integrations-MythicCrucible#crafting) | Runs before a craft completes and can cancel it. This is not a completed-craft notification. |
| [`furniturePlace`](Integrations-MythicCrucible#furniture) | A player places furniture. |
| [`furnitureRemove`](Integrations-MythicCrucible#furniture) | Furniture is removed, with player context or the furniture's location when no player is available. |
| [`furnitureRotate`](Integrations-MythicCrucible#furniture) | A player rotates furniture. |

## MythicEnchants
| Trigger | Description |
|---------|-------------|
| [`enchantApply`](Skills-Triggers-enchantApply) | MythicEnchants applies enchantments to a player's item: table, anvil, command, or (with `source=GENERATED`) an item born already-enchanted. |
| [`anvilPrepareMench`](Skills-Triggers-anvilPrepareMench) | the vanilla anvil recomputes its result item for a MythicEnchants-tracked combine, and supports [`setanvilresult`](Skills-Mechanics-setanvilresult) to override the result. |
| [`menchReload`](Skills-Triggers-menchReload) | MythicEnchants reloads its datapack, skills, and config. |
| [`menchTriggerFire`](Skills-Triggers-menchTriggerFire) | a MythicEnchants enchantment's internal named trigger fires, and requires a `trigger=` filter. |


## Web and Geyser (Premium)

These triggers are built into StarScript Premium and register when the corresponding
integration is enabled. The linked pages describe their filters and event variables.

| Triggers | Description |
|---|---|
| [`onWebResponse`](Addons-Web#triggers-and-event-variables) | An outgoing HTTP request completes, fails or is cancelled. |
| [`onWebRequest`](Addons-Web#triggers-and-event-variables) | An incoming request matches a registered route. |
| [`onWebSocket`](Addons-Web#triggers-and-event-variables) | A WebSocket connection reports an event or message. |
| [`onWebFileHosted`, `onWebPackStatus`](Addons-Web#triggers-and-event-variables) | File publication completes or a player's resource-pack status changes. |
| [`onGeyserJoin`, `onGeyserQuit`, `onGeyserEmote`](Addons-Geyser#triggers-and-response-values) | A Bedrock player joins, leaves or sends a supported emote. |
| [`onGeyserFormSubmit`, `onGeyserFormClose`, `onGeyserFormInvalid`](Addons-Geyser#triggers-and-response-values) | A form sent by StarScript receives a reply, closes, times out or reports an invalid response. |

Use these names with `~`, for example `~onWebResponse` or `~onGeyserJoin`.
Geyser events need the relevant provider; emotes require local Geyser.

## See Also
| Page | Description |
|------|-------------|
| [`Scripts`](Skills-Scripts) | how triggers fit into a script's `Skills:` list. |
| [`Compound Triggers`](Skills-CompoundTriggers) | combines triggers into one named `~onName` token, with any, all, ordered and simultaneous modes. Available in StarScript Free and Premium. |
| [`Mechanics`](Skills-Mechanics) | StarScript's other custom mechanics. |
| [`Conditions`](Skills-Conditions) | StarScript's other custom conditions. |

## Common filters

See [Common Bukkit filters](Skills-Trigger-Filters) for parameters you can combine with the individual event filters below. [`bukkittrigger`](Skills-Conditions-bukkittrigger) provides the same filters in native MythicMobs mob skill lines.
