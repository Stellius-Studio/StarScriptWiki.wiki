## Introduction
StarScript scripts get every MythicMobs condition for free (including MM's generic
`CompareValues`, string-equals, and variable conditions). The conditions below are StarScript's
own additions, for gaps MythicMobs had no built-in equivalent for, mostly text-pattern matching,
CSV-list boolean logic, and a broad set of entity/item/block/player state checks Skript has that
MythicMobs didn't cover.

Used exactly like a built-in MythicMobs condition, via the inline `?condition{...}` syntax on a
skill line, or a `Conditions:`/`TargetConditions:`/`TriggerConditions:` block.

See [Paper and Spigot](Paper-and-Spigot#items-conditions-and-saved-player-data) for client-brand
and resource-pack timing, native state checks and Minecraft-version limits on item components.


## Condition actions
A condition line can end with a MythicMobs
[condition action](https://wiki.mythiccraft.io/mythicmobs/Skills/conditions#condition-actions),
which says what happens when the check passes or fails. StarScript supports the three actions that
cast a skill, in `Conditions:`, `TargetConditions:`, `TriggerConditions:` and inline `?condition`
tokens.

| Action | When it casts | Does the script continue? |
|--------|---------------|---------------------------|
| `cast <skill>` | The condition passes. | Yes. |
| `castinstead <skill>` | The condition passes. | No, the skill replaces the script. |
| `orElseCast <skill>` | The condition fails. | No. |

`<skill>` is a skill or script name, or an inline block of skill lines in square brackets:

```yaml
ShearBonus:
  Trigger: ~onInteract{action=RIGHT_CLICK_BLOCK;hand=HAND;block=[honey_level=5]}
  Conditions:
  - holding{i=shears} orElseCast [ - message{m="<red>You need shears."} @self ]
  - sneaking true cast SneakHarvestEffects
  Skills:
  - dropitem{i=EXPERIENCE 1to3} @origin
```

The action goes after the condition and its optional `true`/`false` argument.

An action also works on one branch of a parenthesised `||` / `&&` condition:

```yaml
  Conditions:
  - (holding{i=GLASS_BOTTLE} || holding{i=shears} cast [ - swingarm @self ])
```

Branches are checked left to right and checking stops as soon as the result is known. Above, the
arm swing happens only when the player is not holding a bottle and is holding shears. A branch
that is never checked never casts its action, so put the action on the branch you expect to
decide the result.


## WorldEdit and FAWE selections

| Condition | Description |
| --- | --- |
| [`hasworldeditselection`](Skills-Conditions-hasworldeditselection) | Checks complete selection or any selected point. |
| [`worldeditselectioncontains`](Skills-Conditions-worldeditselectioncontains) | Tests a target position against the actual selection shape. |
| [`worldeditselectionvolume`](Skills-Conditions-worldeditselectionvolume) | Compares bounding-box volume including air; does not count mapped non-air blocks. |

## Script state and values

| Condition | Description |
| --- | --- |
| [`hasscriptflag`](Skills-Conditions-hasscriptflag) | Checks for a flag or nested value, with an optional nonempty collection check. |
| [`hasscriptinventory`](Skills-Conditions-hasscriptinventory) | Checks the tracked group of the inventory in the current event. |
| [`valuetruthy`](Skills-Conditions-valuetruthy) | Tests a script value's truthiness. |

## Text & list
| Condition | Description |
|-----------|-------------|
| [`stringcontains`](Skills-Conditions-stringcontains) | substring match. |
| [`stringmatches`](Skills-Conditions-stringmatches) | regex match. |
| [`startswith`](Skills-Conditions-startswith) | prefix match. |
| [`endswith`](Skills-Conditions-endswith) | suffix match. |
| [`listany`](Skills-Conditions-listany) | CSV-list any-true logic. |
| [`listall`](Skills-Conditions-listall) | CSV-list all-true logic. |
| [`hasstorage`](Skills-Conditions-hasstorage) | checks storage key presence or exact value inline. |
| [`yamlnode`](Skills-Conditions-yamlnode) | checks whether a cached YAML path exists or has a specific value type. |
| [`jsonnode`](Skills-Conditions-jsonnode) | checks an exact JSON node type or existence using a JSON pointer, including explicit null. |


## Entity state
Allay/Camel/Ghast/Enderman/Wither/Panda/Goat/Horse/Axolotl/Strider-specific checks, plus generic
entity-state checks:

| Condition | Description |
|-----------|-------------|
| [`candupe`](Skills-Conditions-candupe) | true if an Allay can duplicate. |
| [`iscameldashing`](Skills-Conditions-iscameldashing) | true if a Camel is dashing. |
| [`canage`](Skills-Conditions-canage) | true if the target's age is not locked and it can still mature. |
| [`canbreed`](Skills-Conditions-canbreed) | true if the target can breed. |
| [`candespawn`](Skills-Conditions-candespawn) | true if the entity can despawn naturally. |
| [`canpickupitems`](Skills-Conditions-canpickupitems) | true if the entity can pick up items. |
| [`isenderstared`](Skills-Conditions-isenderstared) | true if an Enderman is in its stared aggressive state. |
| [`isentitywet`](Skills-Conditions-isentitywet) | true if the entity is wet. |
| [`iswithercharged`](Skills-Conditions-iswithercharged) | true if a Wither is charged. |
| [`iswitherskullcharged`](Skills-Conditions-iswitherskullcharged) | true if a Wither skull is charged. |
| [`isghastcharging`](Skills-Conditions-isghastcharging) | true if a Ghast is charging its attack. |
| [`iscustomnamevisible`](Skills-Conditions-iscustomnamevisible) | true if the custom name is visible. |
| [`isdancing`](Skills-Conditions-isdancing) | true if the entity is dancing. |
| [`ishorseeating`](Skills-Conditions-ishorseeating) | true if a Horse is eating. |
| [`ishandraised`](Skills-Conditions-ishandraised) | true if the entity has its hand raised or is using an item. |
| [`isinlove`](Skills-Conditions-isinlove) | true if a breedable entity is in love mode. |
| [`isjumping`](Skills-Conditions-isjumping) | true if the entity is jumping. |
| [`isleftHanded`](Skills-Conditions-isleftHanded) | true if the mob is left-handed. |
| [`ispathfinding`](Skills-Conditions-ispathfinding) | true if the entity is currently pathfinding. |
| [`ispersistent`](Skills-Conditions-ispersistent) | true if the entity is marked persistent. |
| [`isplayingdead`](Skills-Conditions-isplayingdead) | true if the entity is playing dead. |
| [`isresponsive`](Skills-Conditions-isresponsive) | true if the entity AI is responsive. |
| [`isriptiding`](Skills-Conditions-isriptiding) | true if the entity is riptiding. |
| [`isscreaming`](Skills-Conditions-isscreaming) | true if the entity is in a screaming variant or state. |
| [`isshivering`](Skills-Conditions-isshivering) | true if the entity is shivering. |
| [`issilent`](Skills-Conditions-issilent) | true if the entity is silent. |
| [`issleeping`](Skills-Conditions-issleeping) | true if the entity is sleeping. |
| [`isswimming`](Skills-Conditions-isswimming) | true if the entity is swimming. |
| [`isticking`](Skills-Conditions-isticking) | true if the entity is actively ticking. |
| [`isvalid`](Skills-Conditions-isvalid) | true if the entity reference is valid. |
| [`hasentitymemory`](Skills-Conditions-hasentitymemory) | true if the living entity has a value for the requested AI memory key. |
| [`isignited`](Skills-Conditions-isignited) | true if the entity is ignited. |
| [`ispandaeating`](Skills-Conditions-ispandaeating) | true if a Panda is eating. |
| [`ispandaonback`](Skills-Conditions-ispandaonback) | true if a Panda is on its back. |
| [`ispandarolling`](Skills-Conditions-ispandarolling) | true if a Panda is rolling. |
| [`ispandascared`](Skills-Conditions-ispandascared) | true if a Panda is scared. |
| [`ispandasneezing`](Skills-Conditions-ispandasneezing) | true if a Panda is sneezing. |


## Block / world / chunk state
| Condition | Description |
|-----------|-------------|
| [`withinworldborder`](Skills-Conditions-withinworldborder) | true if inclusive X/Z block bounds fit entirely inside a loaded world's current global border; Free and Premium. |
| [`isbeehivesedated`](Skills-Conditions-isbeehivesedated) | true if the beehive is sedated or smoked. |
| [`isspawneractivated`](Skills-Conditions-isspawneractivated) | true if a loaded vanilla spawner is activated; requires the optional Paper API and a synchronous check. |
| [`isbellresonating`](Skills-Conditions-isbellresonating) | true if the bell is resonating. |
| [`isbellringing`](Skills-Conditions-isbellringing) | true if the bell is ringing. |
| [`isentitystoragefull`](Skills-Conditions-isentitystoragefull) | true if the storage is full. |
| [`ishangingsignglowing`](Skills-Conditions-ishangingsignglowing) | true if a hanging sign's text is glowing. |
| [`ischunkloaded`](Skills-Conditions-ischunkloaded) | true if the chunk is loaded. |
| [`ispassable`](Skills-Conditions-ispassable) | true if the block is passable. |
| [`islidopen`](Skills-Conditions-islidopen) | true if the container lid is open. |
| [`ispvpenabled`](Skills-Conditions-ispvpenabled) | true if world PvP is enabled. |
| [`isredstonepowered`](Skills-Conditions-isredstonepowered) | true if the block's redstone power level matches a range. |
| [`isslimechunk`](Skills-Conditions-isslimechunk) | true if the chunk is a slime chunk. |
| [`precipitation`](Skills-Conditions-precipitation) | true if the location's possible precipitation type matches. |
| [`hasblockstate`](Skills-Conditions-hasblockstate) | true if a block has the given BlockData state. |
| [`blockstatevaluematches`](Skills-Conditions-blockstatevaluematches) | true if a block's BlockData state value matches. |
| [`hasblocknbt`](Skills-Conditions-hasblocknbt) | true if a tile entity has the given NBT tag. |
| [`chunkcontainsblockdata`](Skills-Conditions-chunkcontainsblockdata) | true if the chunk has at least one block matching a blockdata string. |
| [`isblocktagged`](Skills-Conditions-isblocktagged) | true if the target block belongs to a given vanilla block tag. |
| [`isblocksolid`](Skills-Conditions-isblocksolid) | true if the target block's material is solid. |


## Item / equippable-component state
| Condition | Description |
|-----------|-------------|
| [`inhand`](Skills-Conditions-inhand) | Checks the main hand, off hand or either hand using Mythic item matching. |
| [`isitemunbreakable`](Skills-Conditions-isitemunbreakable) | true if the item is unbreakable. |
| [`isequipdispensable`](Skills-Conditions-isequipdispensable) | true if the equippable item is dispensable. |
| [`isequipswappable`](Skills-Conditions-isequipswappable) | true if the equippable item is swappable. |
| [`isequipdamageonhurt`](Skills-Conditions-isequipdamageonhurt) | true if the equippable item takes damage on hurt. |
| [`isequiponinteract`](Skills-Conditions-isequiponinteract) | true if the equippable item equips on interact. |
| [`hascustommodeldata`](Skills-Conditions-hascustommodeldata) | true if the item has custom model data. |
| [`hasenchantglintoverride`](Skills-Conditions-hasenchantglintoverride) | true if the item has an enchant glint override. |
| [`hasitemtooltip`](Skills-Conditions-hasitemtooltip) | true if the item tooltip is enabled. |
| [`isitemfireresistant`](Skills-Conditions-isitemfireresistant) | true if the item is fire resistant. |
| [`ispotioneffecthasicon`](Skills-Conditions-ispotioneffecthasicon) | true if the potion effect has its icon flag. |
| [`ispotioneffecthasparticles`](Skills-Conditions-ispotioneffecthasparticles) | true if the potion effect has its particles flag. |
| [`ispotiontypeinstant`](Skills-Conditions-ispotiontypeinstant) | true if the potion type is instant. |
| [`haslootable`](Skills-Conditions-haslootable) | true if the target has a lootable state or seed. |
| [`willdespawn`](Skills-Conditions-willdespawn) | true if the item or entity will despawn. |
| [`hascomponent`](Skills-Conditions-hascomponent) | true if the item has the specified data component. |
| [`isdamageresistant`](Skills-Conditions-isdamageresistant) | true if the item has damage resistance. |
| [`itemmodel`](Skills-Conditions-itemmodel) | true if the caster's held item's client-side model key equals a given value. |
| [`custommodeldataequals`](Skills-Conditions-custommodeldataequals) | true if the caster's main-hand item's legacy custom model data equals a given value. |
| [`triggeritem`](Skills-Conditions-triggeritem) | Matches the stack that triggered the skill using Mythic's item matcher. |
| [`triggeritemmaterial`](Skills-Conditions-triggeritemmaterial) | Checks vanilla material, Mythic item ID, or both, with optional slot selection. |


## Material one-liners
| Condition | Description |
|-----------|-------------|
| [`isitemblock`](Skills-Conditions-isitemblock) | true if the material is a placeable block. |
| [`isitemedible`](Skills-Conditions-isitemedible) | true if the material is edible. |
| [`isitemflammable`](Skills-Conditions-isitemflammable) | true if the material is flammable. |
| [`isitemfuel`](Skills-Conditions-isitemfuel) | true if the material can be used as fuel. |
| [`isiteminteractable`](Skills-Conditions-isiteminteractable) | true if the material is interactable. |
| [`isitemoccluding`](Skills-Conditions-isitemoccluding) | true if the material is occluding. |
| [`isitemsolid`](Skills-Conditions-isitemsolid) | true if the material is solid. |
| [`isitemstackable`](Skills-Conditions-isitemstackable) | true if the item's max stack size matches a range. |
| [`isitemtransparent`](Skills-Conditions-isitemtransparent) | true if the material is transparent. |
| [`isitemtagged`](Skills-Conditions-isitemtagged) | true if the material matches a tag. |


## Player / server / misc
| Condition | Description |
|-----------|-------------|
| [`caninventoryfit`](Skills-Conditions-caninventoryfit) | true if an inventory can fit the given item set. |
| [`hasstarmenuopen`](Skills-Conditions-hasstarmenuopen) | true if the evaluated player has a StarScript menu open, optionally by script name. |
| [`hasinventoryopen`](Skills-Conditions-hasinventoryopen) | checks an open inventory view, optionally by type/title, excluding the default player view. |
| [`isplayertimerelative`](Skills-Conditions-isplayertimerelative) | true if the player's displayed time advances relative to world time. |
| [`hasplayertimeoverride`](Skills-Conditions-hasplayertimeoverride) | true if the player has fixed time or a nonzero time offset. |
| [`isplayerlisted`](Skills-Conditions-isplayerlisted) | checks whether the caster/viewer lists a target player in its tablist; requires Paper. |
| [`isscorepresent`](Skills-Conditions-isscorepresent) | distinguishes an unset main-scoreboard score from an explicitly stored zero. |
| [`clientweatheris`](Skills-Conditions-clientweatheris) | checks a player's clear/downfall override or normal world weather state. |
| [`clientcookiestate`](Skills-Conditions-clientcookiestate) | checks a retained client-cookie request state for the evaluated player. |
| [`fileexists`](Skills-Conditions-fileexists) | true if a sandboxed file or directory exists (needs `FileOps.Enabled`). |
| [`canfly`](Skills-Conditions-canfly) | true if the player can fly. |
| [`canseechatcolors`](Skills-Conditions-canseechatcolors) | true if the player can see chat colors. |
| [`canseemessages`](Skills-Conditions-canseemessages) | true if the player can receive messages. |
| [`haschatfiltering`](Skills-Conditions-haschatfiltering) | true if the player has chat filtering enabled. |
| [`hasclientweather`](Skills-Conditions-hasclientweather) | true if the player has a client weather override. |
| [`hasmetadata`](Skills-Conditions-hasmetadata) | true if the object has a metadata key. |
| [`haspersistentdatatag`](Skills-Conditions-haspersistentdatatag) | true if the object has a persistent data tag. |
| [`hasplayedbefore`](Skills-Conditions-hasplayedbefore) | true if the player has joined before. |
| [`hasresourcepack`](Skills-Conditions-hasresourcepack) | true if the player has accepted or has the resource pack. |
| [`hasscoreboardtag`](Skills-Conditions-hasscoreboardtag) | true if the entity has the scoreboard tag. |
| [`isbanned`](Skills-Conditions-isbanned) | true if the player, profile, or IP is banned. |
| [`isleashed`](Skills-Conditions-isleashed) | true if the target is currently leashed. |
| [`ownedbyother`](Skills-Conditions-ownedbyother) | true if the target is a tameable entity owned by someone other than the caster. |
| [`hascustomname`](Skills-Conditions-hascustomname) | true if the target has a custom name string set. |
| [`isserverop`](Skills-Conditions-isserverop) | true if the player is an operator. |
| [`ispluginenabled`](Skills-Conditions-ispluginenabled) | true if the plugin is enabled. |
| [`ispressingkey`](Skills-Conditions-ispressingkey) | true if the tracked client key is currently pressed. |
| [`iswhitelistenabled`](Skills-Conditions-iswhitelistenabled) | true if the server whitelist is enabled. |
| [`istextdisplayshadowed`](Skills-Conditions-istextdisplayshadowed) | true if the text display has shadow enabled. |
| [`istextdisplayseethrough`](Skills-Conditions-istextdisplayseethrough) | true if the text display is see-through. |
| [`timecompare`](Skills-Conditions-timecompare) | compares two epoch-second values, e.g. an expiry/cooldown check against a stored timestamp. |


## Client-facing checks (PacketEvents)
Requires the [PacketEvents](https://www.spigotmc.org/resources/packetevents.80279/) plugin.

| Condition | Description |
|-----------|-------------|
| [`clienttype`](Skills-Conditions-clienttype) | classifies the caster's client mod-loader (vanilla/Forge/Fabric/NeoForge/other). |
| [`clientversion`](Skills-Conditions-clientversion) | compares the caster's real client protocol version against a target release. |
| [`ping`](Skills-Conditions-ping) | compares the caster's round-trip ping against a target. |
| [`viewdistance`](Skills-Conditions-viewdistance) | compares the caster's client-configured view distance against a target. |


## LuckPerms
Requires the [LuckPerms](https://luckperms.net/) plugin.

| Condition | Description |
|-----------|-------------|
| [`islpgroup`](Skills-Conditions-islpgroup) | checks whether the caster is a member (directly or via inheritance) of a LuckPerms group. |
| [`haslpmeta`](Skills-Conditions-haslpmeta) | checks the caster's LuckPerms meta value for a key, optionally against an exact value. |


## Event-scoped
Read a skill variable a specific trigger exposes: only meaningful on a skill bound to that
trigger.

| Condition | Description |
|-----------|-------------|
| [`eggwillhatch`](Skills-Conditions-eggwillhatch) | reads whether an [`eggThrow`](Skills-Triggers-eggThrow) event will hatch. |
| [`willconsumefirework`](Skills-Conditions-willconsumefirework) | reads whether an [`elytraBoost`](Skills-Triggers-elytraBoost) event will consume the firework. |
| [`haslootitem`](Skills-Conditions-haslootitem) | true if the pending loot/drop list ([`lootGenerate`](Skills-Triggers-lootGenerate)/[`entityLootGenerate`](Skills-Triggers-entityLootGenerate)/[`blockDropItem`](Skills-Triggers-blockDropItem)) contains a matching item. |
| [`islootchest`](Skills-Conditions-islootchest) | true if the target block is a container marked by `marklootchest`. |
| [`islootgeneratetable`](Skills-Conditions-islootgeneratetable) | true if the current [`lootGenerate`](Skills-Triggers-lootGenerate) event's table matches a given namespaced key. |


## Advancements
| Condition | Description |
|-----------|-------------|
| [`hasadvancement`](Skills-Conditions-hasadvancement) | true if the caster, as a player, has completed the given advancement. |
| [`hasadvancementcriteria`](Skills-Conditions-hasadvancementcriteria) | true if the player has the specified advancement criteria. |


## Server tick manager
| Condition | Description |
|-----------|-------------|
| [`isserverfrozen`](Skills-Conditions-isserverfrozen) | true if the server tick loop is frozen. |
| [`isserverrunningnormally`](Skills-Conditions-isserverrunningnormally) | true if the server is running in normal tick mode. |
| [`isserversprinting`](Skills-Conditions-isserversprinting) | true if the server is currently sprinting ticks. |
| [`isserverstepping`](Skills-Conditions-isserverstepping) | true if the server is in step-tick mode. |
| [`isentitytickfrozen`](Skills-Conditions-isentitytickfrozen) | true if entity ticking is frozen. |
| [`canblockrandomtick`](Skills-Conditions-canblockrandomtick) | true if the block can receive a random tick. |


## Team / scoreboard
| Condition | Description |
|-----------|-------------|
| [`isteamregistered`](Skills-Conditions-isteamregistered) | true if the scoreboard team exists. |
| [`isobjectivemodifiable`](Skills-Conditions-isobjectivemodifiable) | true if the scoreboard objective is modifiable. |


## Structure blocks
| Condition | Description |
|-----------|-------------|
| [`structureexists`](Skills-Conditions-structureexists) | true if the named structure template exists. |


## NBT
| Condition | Description |
|-----------|-------------|
| [`hasnbttag`](Skills-Conditions-hasnbttag) | true if the item has the specified NBT tag or path. |


## Per-player sidebar (FastBoard)
| Condition | Description |
|-----------|-------------|
| [`isboardon`](Skills-Conditions-isboardon) | true if the player's sidebar is enabled or visible. |


## Persisted regions
| Condition | Description |
|-----------|-------------|
| [`regionexists`](Skills-Conditions-regionexists) | true if the named persisted region exists. |
| [`inregion`](Skills-Conditions-inregion) | true if the location or entity is inside the region. |
| [`isregionowner`](Skills-Conditions-isregionowner) | true if the player is an owner of the region. |
| [`isregionmember`](Skills-Conditions-isregionmember) | true if the player is a member of the region. |


## Recipes
| Condition | Description |
|-----------|-------------|
| [`hasdiscoveredrecipe`](Skills-Conditions-hasdiscoveredrecipe) | true if the player has discovered the recipe key. |


## MythicEnchants
Full condition surface for MythicEnchants integration. Most item-checking conditions below share
a `slot=` config field (`hand` (default), `offhand`, `head`, `chest`, `legs`, `feet`) selecting
which equipment slot's item to check.

| Condition | Description |
|-----------|-------------|
| [`ismenchregistered`](Skills-Conditions-ismenchregistered) | true if an id is a registered MythicEnchants enchantment. |
| [`hasmenchenchant`](Skills-Conditions-hasmenchenchant) | true if an item carries a given enchantment at or above a level. |
| [`ismenchenchanted`](Skills-Conditions-ismenchenchanted) | true if an item carries any MythicEnchants enchantment. |
| [`hasmenchstoredenchant`](Skills-Conditions-hasmenchstoredenchant) | true if an item, such as a book, carries a given stored enchantment. |
| [`ismenchenchanttooltiphidden`](Skills-Conditions-ismenchenchanttooltiphidden) | true if an item's real enchantment tooltip is hidden. |
| [`ismenchenchantvalidfor`](Skills-Conditions-ismenchenchantvalidfor) | true if a given enchantment is valid for an item. |
| [`ismenchcursed`](Skills-Conditions-ismenchcursed) | true if an enchantment id, or an item's enchants, are cursed. |
| [`ismenchtreasure`](Skills-Conditions-ismenchtreasure) | true if an id is a treasure-only enchantment. |
| [`ismenchtradeable`](Skills-Conditions-ismenchtradeable) | true if an id is a villager-tradeable enchantment. |
| [`menchcounterrange`](Skills-Conditions-menchcounterrange) | true if a MythicEnchants counter's value matches a range expression. |
| [`hasmenchpdc`](Skills-Conditions-hasmenchpdc) | true if an item has a MythicEnchants-namespaced PDC value under a key. |
| [`matchesmenchitemref`](Skills-Conditions-matchesmenchitemref) | true if an item matches a single prefixed custom-item ref. |
| [`ismenchenabled`](Skills-Conditions-ismenchenabled) | true if an enchantment's effects are enabled. |
| [`ismenchreagentdeclared`](Skills-Conditions-ismenchreagentdeclared) | true if a key has a declared reagent definition. |
| [`menchmobenchantoverride`](Skills-Conditions-menchmobenchantoverride) | checks a mob's per-mob applicability override for an enchantment. |
| [`menchhasmoboverrides`](Skills-Conditions-menchhasmoboverrides) | true if a mob has any ApplicableEnchants overrides defined. |
| [`menchenchantimmune`](Skills-Conditions-menchenchantimmune) | true if the targeted entity carries a MythicEnchants enchantment-immunity flag. |
| [`hasmenchvanillabindingcurse`](Skills-Conditions-hasmenchvanillabindingcurse) | true if an item is marked with a vanilla binding curse by MythicEnchants tracking. |
| [`hasmenchvanillavanishingcurse`](Skills-Conditions-hasmenchvanillavanishingcurse) | true if an item is marked with a vanilla vanishing curse by MythicEnchants tracking. |
| [`ismenchanvilflag`](Skills-Conditions-ismenchanvilflag) | checks an anvil or grindstone boolean config flag. |
| [`ismenchmigrated`](Skills-Conditions-ismenchmigrated) | true if an enchant has a configured migration target. |
| [`ismenchorphaned`](Skills-Conditions-ismenchorphaned) | true if an enchant is orphaned or stale. |
| [`ismenchenchantabletag`](Skills-Conditions-ismenchenchantabletag) | true if a ref is a recognized enchantable tag. |
| [`ismenchtableenabled`](Skills-Conditions-ismenchtableenabled) | true if the custom enchanting table feature is enabled. |


## Web and Geyser (Premium)

These conditions are built into StarScript Premium and require the corresponding integration
to be enabled. Geyser conditions also need Geyser/Floodgate to supply Bedrock player data.

| Conditions | Description |
|---|---|
| [`httppending`, `httpcomplete`, `httpsuccess`, `httpstatus`](Addons-Web#conditions) | Check an HTTP request or its stored result. |
| [`webjsonvalid`, `webjsonhas`, `webjsonequals`](Addons-Web#conditions) | Check JSON input or stored documents. |
| [`webserverrunning`, `webrouteexists`, `webfileexists`, `websocketconnected`, `webpackstatus`](Addons-Web#conditions) | Check Web services, hosted files, connections and pack status. |
| [`isgeyserplayer`, `isfloodgateplayer`, `isgeyserlinked`, `haslocalgeyser`](Addons-Geyser#conditions) | Identify Bedrock players and available provider information. |
| [`geyserdevice`, `geyserinput`, `geyserui`, `geyserlanguage`, `geyserversion`, `hasgeyserform`](Addons-Geyser#conditions) | Check client details or a pending StarScript form. |

## Java reflection (Premium)
| Condition | Description |
|-----------|-------------|
| [`javacheck`](Skills-Conditions-javacheck) | evaluates a static Java method or field via reflection and compares it against an expected value. |


## See Also
| Page | Description |
|------|-------------|
| [`Scripts`](Skills-Scripts) | how conditions fit into a script's `Skills:` list. |
| [`Mechanics`](Skills-Mechanics) | StarScript's custom mechanics. |
| [`Targeters`](Skills-Targeters) | StarScript's custom targeters, including one that filters targets by a condition list. |
| [`Extension Scripting`](Skills-extensions) | write your own conditions in Java or JS. |

## Inventory queries and deferred work

| Condition | Description |
|-----------|-------------|
| [`itemsmatch`](Skills-Conditions-itemsmatch) | Counts items with the shared provider/meta/PDC matcher. |
| [`hasdeferredwork`](Skills-Conditions-hasdeferredwork) | Checks persistent delivery or job receipts. |
| [`hasdelivery`](Skills-Conditions-hasdeferredwork) | Checks item-delivery receipts. |
| [`hasjob`](Skills-Conditions-hasdeferredwork) | Checks delayed-job receipts. |

## Trigger context

Use [`bukkittrigger`](Skills-Conditions-bukkittrigger) to check the existing event context in a native MythicMobs or StarScript skill.
