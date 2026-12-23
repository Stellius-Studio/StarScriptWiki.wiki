## Introduction
StarScript scripts get every MythicMobs mechanic for free. The mechanics below are
StarScript's own additions, for gaps MythicMobs (and its addons) had no built-in equivalent for.

See [Paper and Spigot](Paper-and-Spigot) for brewing, smithing, trade limits, text formatting,
biome refresh and other platform differences. Shared mechanic syntax does not always mean
identical server behavior.


Collections and Java/JavaScript tools have their own [Advanced Mechanics](Advanced-Mechanics)
section, with detailed guides and complete examples.

## Skill results

| Mechanic | Description |
|----------|-------------|
| [skillresult](Skills-Mechanics-callfunction) | Runs another skill and saves its answer. Aliases: `callfunction`, `functioncall`. |
| [sendresult](Skills-Mechanics-returnvalue) | Sends the answer back and stops the called skill. Alias: `returnvalue`. |

## Skill execution and state

| Mechanic | Description |
| --- | --- |
| [`awaitskill`](Skills-Mechanics-awaitskill) | Starts a skill and continues from a completion callback. |
| [`injectskill`](Skills-Mechanics-injectskill) | Runs a skill fragment with the caller's variables and waits for it to finish. |
| [`iterateskill`](Skills-Mechanics-iterateskill) | Runs a skill for each list entry or map value. |
| [`skilltask`](Skills-Mechanics-skilltask) | Schedules, queries or cancels a named delayed skill. |
| [`scriptflag`](Skills-Mechanics-scriptflag) | Reads and updates flags, including lists and indexed values. |
| [`openstarinventory`](Skills-Mechanics-openstarinventory) | Opens a temporary inventory with an optional structured contents map. |
| [`scriptinventory`](Skills-Mechanics-scriptinventory) | Builds and tracks a temporary inventory in several skill steps. |

## Admin / Moderation
| Mechanic | Description |
|----------|-------------|
| [`ban`](Skills-Mechanics-ban) | bans a player. |
| [`pardon`](Skills-Mechanics-pardon) | unbans a player. |
| [`kick`](Skills-Mechanics-kick) | kicks a player. |
| [`op`](Skills-Mechanics-op) | sets or clears operator status. |
| [`pvp`](Skills-Mechanics-pvp) | toggles PvP for a world. |
| [`whitelist`](Skills-Mechanics-whitelist) | toggles the server whitelist. |
| [`connect`](Skills-Mechanics-connect) | sends a player to another backend server, such as BungeeCord or Velocity. |
| [`transferplayer`](Skills-Mechanics-transferplayer) | sends a player a native client transfer request for a destination host and port. |
| [`sendpluginmessage`](Skills-Mechanics-sendpluginmessage) | relays a custom multi-field payload to another backend server or a named player, over the same proxy channel family as `connect`. |
| [`stopserver`](Skills-Mechanics-stopserver) | shuts down the server. |


## Entity state
| Mechanic | Description |
|----------|-------------|
| [`ssbindhitbox`](Skills-Mechanics-ssbindhitbox) | Binds a real mob to sub-hitboxes and runs a skill targeting the new mob. |
| [`persistent`](Skills-Mechanics-persistent) | toggles whether an entity persists. |
| [`silent`](Skills-Mechanics-silent) | toggles whether an entity is silent. |
| [`customnamevisible`](Skills-Mechanics-customnamevisible) | toggles custom-name visibility. |
| [`allayduplication`](Skills-Mechanics-allayduplication) | controls an Allay's duplication ability. |
| [`goathorns`](Skills-Mechanics-goathorns) | controls a Goat's horns, screaming state, and ram behavior. |
| [`pandastate`](Skills-Mechanics-pandastate) | controls a Panda's animation state and genes. |
| [`wardendisturbance`](Skills-Mechanics-wardendisturbance) | controls a Warden's anger and disturbance sensing. |
| [`ageentity`](Skills-Mechanics-ageentity) | ages a baby animal to adult (or sets a specific age), or sets a dropped item's despawn timer. |
| [`setdespawn`](Skills-Mechanics-setdespawn) | overrides an entity's natural despawn behaviour (TRUE/FALSE/PERSISTENT). |
| [`sethealthscale`](Skills-Mechanics-sethealthscale) | sets how many hearts a player's client renders their health bar as, independent of real max health. |
| [`playdead`](Skills-Mechanics-playdead) | makes an Axolotl play dead (or stop). |
| [`setstuckarrows`](Skills-Mechanics-setstuckarrows) | sets the number of arrows stuck in the target entity's body. |
| [`minecartphysics`](Skills-Mechanics-minecartphysics) | tunes a minecart's speed/drag or gives it a velocity shove. |


## Villager
| Mechanic | Description |
|----------|-------------|
| [`addvillagertrade`](Skills-Mechanics-addvillagertrade) | adds a trade, with custom items/enchants/NBT/attributes and optional permanent use limits. |
| [`removevillagertrade`](Skills-Mechanics-removevillagertrade) | removes one trade by its slot. |
| [`clearvillagertrades`](Skills-Mechanics-clearvillagertrades) | removes every trade. |
| [`getvillagertrades`](Skills-Mechanics-getvillagertrades) | reads a summary of current trades/slots into a skill variable. |
| [`setvillagerprofession`](Skills-Mechanics-setvillagerprofession) | sets a villager's profession. |
| [`setvillagertype`](Skills-Mechanics-setvillagertype) | sets a villager's biome type (robe color). |
| [`setvillagerlevel`](Skills-Mechanics-setvillagerlevel) | sets a villager's trade level directly. |
| [`setvillagerexperience`](Skills-Mechanics-setvillagerexperience) | sets or adds a villager's trading experience. |
| [`convertvillager`](Skills-Mechanics-convertvillager) | cures a zombie villager (with the vanilla countdown) or zombifies a villager. |


## Player data

Native player-data saves and restores work without StarSync. The [item-storage guide](Skills-PlayerData-ItemCatalog) covers native mode and the shared item catalog provided by the entirely optional [StarSync addon](Addons-StarSync).

| Mechanic | Description |
|----------|-------------|
| [`queueskill`](Skills-Mechanics-queueskill) | persists a skill to auto-cast the next time a (possibly offline) player joins. |
| [`serializeplayerdata`](Skills-Mechanics-serializeplayerdata) | captures inventory/enderchest/stats/effects/pdc/advancements into a portable string. |
| [`deserializeplayerdata`](Skills-Mechanics-deserializeplayerdata) | applies a string from `serializeplayerdata` back onto a player. |
| [`deathkeeparmor`](Skills-Mechanics-deathkeeparmor) | snapshots worn armor and slot-matched drops on death, with a durability penalty. |
| [`restoredeathkeep`](Skills-Mechanics-restoredeathkeep) | restores armor/items snapshotted by `deathkeeparmor`. |


## Item cosmetics
| Mechanic | Description |
|----------|-------------|
| [`itemcolor`](Skills-Mechanics-itemcolor) | recolors leather armor, potions, or maps. |
| [`itemglint`](Skills-Mechanics-itemglint) | forces or clears an item's enchant glint. |
| [`itemdata`](Skills-Mechanics-itemdata) | applies metadata/PDC action blocks to an item. |
| [`setslot`](Skills-Mechanics-setslot) | edits existing items or GUI icons in selected inventory slots. |
| [`opentablist`](Skills-Tablists#opening-and-closing) | opens a named tablist layout; aliases `showtablist`, `settablist`. |
| [`closetablist`](Skills-Tablists#opening-and-closing) | stops a layout and restores the previous list; alias `hidetablist`. |
| [`exporttablistpack`](Skills-Tablists#resource-pack-icons) | exports local tablist PNGs and font mappings as a resource-pack ZIP. |
| [`itemtooltip`](Skills-Mechanics-itemtooltip) | hides or shows an item's tooltip. |
| [`setcustommodeldata`](Skills-Mechanics-setcustommodeldata) | sets the caster's main-hand item's legacy single-int custom model data. |


## Item lore
| Mechanic | Description |
|----------|-------------|
| [`setloreline`](Skills-Mechanics-setloreline) | replaces an item's lore, or one line of it, with MiniMessage text. |
| [`addloreline`](Skills-Mechanics-addloreline) | appends one MiniMessage lore line to an item. |
| [`clearlore`](Skills-Mechanics-clearlore) | removes an item's entire lore. |
| [`getlore`](Skills-Mechanics-getlore) | reads an item's lore (or one line of it) into a skill variable. |


## Durability
| Mechanic | Description |
|----------|-------------|
| [`setdurability`](Skills-Mechanics-setdurability) | sets an item's remaining durability. |
| [`setmaxdurability`](Skills-Mechanics-setmaxdurability) | overrides an item's max durability. |


## Entity metadata
| Mechanic | Description |
|----------|-------------|
| [`setmetadata`](Skills-Mechanics-setmetadata) | sets Bukkit metadata on the caster/target entity. |
| [`getmetadata`](Skills-Mechanics-getmetadata) | reads Bukkit metadata on the caster/target entity into a skill variable. |
| [`removemetadata`](Skills-Mechanics-removemetadata) | removes Bukkit metadata from the caster/target entity. |


## Entity snapshots
| Mechanic | Description |
|----------|-------------|
| [`getentitysnapshot`](Skills-Mechanics-getentitysnapshot) | captures the target entity's full NBT as a SNBT string, optionally removing it. |
| [`spawnentitysnapshot`](Skills-Mechanics-spawnentitysnapshot) | spawns an entity from a SNBT snapshot string at the target location. |
| [`captureentity`](Skills-Mechanics-captureentity) | snapshots an entity onto a carrier item (frog bucket / pet carrier) and removes it from the world. |
| [`releaseentity`](Skills-Mechanics-releaseentity) | spawns a captured entity back from a carrier item and consumes it. |


## Player time

| Mechanic | Description |
|----------|-------------|
| [`playertime`](Skills-Mechanics-playertime) | sets a player's displayed time or world-time offset, or resets it to normal. |
| [`getplayertime`](Skills-Mechanics-getplayertime) | reads displayed time, world-time offset, or relative mode into a skill variable. |


## Gameplay state

| Mechanic | Description |
|----------|-------------|
| [`regenrate`](Skills-Mechanics-regenrate) | sets or resets saturated/unsaturated food-based regeneration intervals on Paper. |
| [`setmaxnodamageticks`](Skills-Mechanics-setmaxnodamageticks) | changes a living entity's maximum damage-immunity duration. |
| [`removeattributemodifier`](Skills-Mechanics-removeattributemodifier) | removes an entity attribute modifier by namespaced key. |
| [`entitymemory`](Skills-Mechanics-entitymemory) | reads, sets, or clears supported typed AI memory values. |
| [`setspawnerstate`](Skills-Mechanics-setspawnerstate) | updates validated vanilla spawner settings without loading chunks. |
| [`worldspawnlimit`](Skills-Mechanics-worldspawnlimit) | sets or resets a world's vanilla spawn-category cap. |


## Client state

| Mechanic | Description |
|----------|-------------|
| [`clientweather`](Skills-Mechanics-clientweather) | gives a player clear/downfall weather or restores world weather. |
| [`storeclientcookie`](Skills-Mechanics-storeclientcookie) | stores namespaced client-cookie bytes on a compatible client. |
| [`retrieveclientcookie`](Skills-Mechanics-retrieveclientcookie) | retrieves a client cookie asynchronously with named completion/error/timeout callbacks. |
| [`clientcookieresult`](Skills-Mechanics-clientcookieresult) | reads a retained cookie request's fields into skill variables. |


## Client-side illusions & overrides (PacketEvents)
Requires the PacketEvents plugin. None of these change the real server-side state; only the
chosen player(s)/`audience=` sees the override; everyone else, and the server itself, sees the
real thing underneath.

| Mechanic | Description |
|----------|-------------|
| [`itemfakemodel`](Skills-Mechanics-itemfakemodel) | makes an item look like a different model to a chosen audience. |
| [`itemfakematerial`](Skills-Mechanics-itemfakematerial) | makes an item appear as a different material to a chosen audience. |
| [`itemrestoremodel`](Skills-Mechanics-itemrestoremodel) | ends a fake item model/material illusion. |
| [`itemrestorematerial`](Skills-Mechanics-itemrestorematerial) | ends a fake item material/model illusion (symmetric alias of `itemrestoremodel`). |
| [`setfakeblock` / `fakeblock`](Skills-Mechanics-setfakeblock) | shows tracked per-player block previews with IDs, groups and expiry. |
| [`loadschematic`](Skills-Mechanics-loadschematic) | shows timed viewer-only schematic previews using WorldEdit or FAWE. |
| [`showselection`](Skills-Mechanics-showselection) | maps a live WorldEdit/FAWE selection with optimized packet shulkers or native/display bounds. |
| [`hideselection`](Skills-Mechanics-hideselection) | cancels pending selection mapping and removes its markers. |
| [`showstructurebounds`](Skills-Mechanics-showstructurebounds) | shows cuboid outlines for corners, regions or sized areas, using native bounds or 12 packet display edges. |
| [`hidestructurebounds`](Skills-Mechanics-hidestructurebounds) | removes native bounds or packet display edges and restores any overridden world blocks. |
| [`setworldeditselection`](Skills-Mechanics-setworldeditselection) | sets a WorldEdit/FAWE primary or secondary selection point. |
| [`getworldeditselection`](Skills-Mechanics-getworldeditselection) | reads selection completeness, shape and bounds into variables. |
| [`clearworldeditselection`](Skills-Mechanics-clearworldeditselection) | clears selection points while retaining the selector type. |
| [`rotateschematic` / `rotatepreview`](Skills-Mechanics-rotateschematic) | rotates a loaded schematic preview while retaining its anchor and expiry. |
| [`restorefakeblocks`](Skills-Mechanics-restorefakeblocks) | removes previews and restores current real blocks for a viewer. |
| [`entityappearance`](Skills-Mechanics-entityappearance) | Hides, replaces, animates, or restores an entity's appearance for selected viewers. |
| [`fakeentity`](Skills-Mechanics-fakeentity) | Shows a private mob, full model or single bone at a location. |
| [`fakechangepart` / `fakepart`](Skills-Mechanics-fakechangepart) | Places a source bone in a live model's empty slot for selected viewers. |
| [`removefakeentities`](Skills-Mechanics-removefakeentities) | removes a viewer's fake entities and private colour teams. |
| [`setserverbrand`](Skills-Mechanics-setserverbrand) | overrides the F3 server-brand string a player's client shows. |
| [`setserverlinks`](Skills-Mechanics-setserverlinks) | sends a player a custom server-links (pause menu) list. |
| [`setsimulationdistance`](Skills-Mechanics-setsimulationdistance) | overrides the simulation-distance value a player's client shows. |
| [`setviewdistance`](Skills-Mechanics-setviewdistance) | overrides the view-distance value a player's client shows. |
| [`setplayerdifficulty`](Skills-Mechanics-setplayerdifficulty) | overrides the difficulty a player's client displays. |
| [`sendresourcepack`](Skills-Mechanics-sendresourcepack) | sends a resource pack by URL/hash, with a removable id. |
| [`removeresourcepack`](Skills-Mechanics-removeresourcepack) | removes a resource pack previously sent by `sendresourcepack`. |
| [`opensign`](Skills-Mechanics-opensign) | opens the client sign-edit screen and runs a skill with the four submitted lines. |


## Item components
Modern (1.21.2+) per-item data-component mechanics, a 1:1 port of SkBee's item-component
expressions/sections. Every mechanic below shares a `slot=` config field (`hand` (default),
`offhand`, `head`, `chest`, `legs`, `feet`) selecting which equipment slot's item to modify.

| Mechanic | Description |
|----------|-------------|
| [`foodcomponent`](Skills-Mechanics-foodcomponent) | sets nutrition, saturation, and can-always-eat. |
| [`equippablecomponent`](Skills-Mechanics-equippablecomponent) | sets equip slot, sound, dispensable state, and swappable state. |
| [`consumablecomponent`](Skills-Mechanics-consumablecomponent) | sets eating or drinking animation, sound, and consume effects. |
| [`toolcomponent`](Skills-Mechanics-toolcomponent) | sets mining speed and per-block mining rules. |
| [`weaponcomponent`](Skills-Mechanics-weaponcomponent) | sets melee durability cost and shield-disable duration. |
| [`blocksattackscomponent`](Skills-Mechanics-blocksattackscomponent) | makes an item block attacks, shield-style. |
| [`tooltipdisplaycomponent`](Skills-Mechanics-tooltipdisplaycomponent) | hides the tooltip or individual component lines. |
| [`attackrangecomponent`](Skills-Mechanics-attackrangecomponent) | sets melee attack-reach overrides. |
| [`adventurepredicate`](Skills-Mechanics-adventurepredicate) | sets which blocks an item can place or break in Adventure mode. |
| [`custommodeldatacomponent`](Skills-Mechanics-custommodeldatacomponent) | sets the modern list-based custom model data. |
| [`deathprotectioncomponent`](Skills-Mechanics-deathprotectioncomponent) | makes an item act like a totem of undying. |
| [`fireworkscomponent`](Skills-Mechanics-fireworkscomponent) | sets a firework rocket's flight duration and explosions. |
| [`fireworkexplosioncomponent`](Skills-Mechanics-fireworkexplosioncomponent) | sets a firework star's own explosion effect. |
| [`instrumentcomponent`](Skills-Mechanics-instrumentcomponent) | sets a goat horn's played instrument. |
| [`jukeboxplayablecomponent`](Skills-Mechanics-jukeboxplayablecomponent) | makes an item playable in a jukebox. |
| [`kineticweaponcomponent`](Skills-Mechanics-kineticweaponcomponent) | sets mace-style knockback and dismount properties. |
| [`piercingweaponcomponent`](Skills-Mechanics-piercingweaponcomponent) | marks an item as a trident-style piercing weapon. |
| [`potioncontentscomponent`](Skills-Mechanics-potioncontentscomponent) | sets a potion item's base type, color, name, and effects. |
| [`profilecomponent`](Skills-Mechanics-profilecomponent) | sets a player-head item's owning profile or skin. |
| [`swinganimationcomponent`](Skills-Mechanics-swinganimationcomponent) | sets the arm-swing animation played on use. |
| [`usecooldowncomponent`](Skills-Mechanics-usecooldowncomponent) | sets the cooldown applied after using an item. |
| [`useeffectscomponent`](Skills-Mechanics-useeffectscomponent) | sets movement effects applied while using an item. |
| [`bundlecontents`](Skills-Mechanics-bundlecontents) | sets, adds, or removes a bundle item's contents. |
| [`setchargedprojectiles`](Skills-Mechanics-setchargedprojectiles) | sets a crossbow's loaded projectiles. |
| [`containercomponent`](Skills-Mechanics-containercomponent) | sets a shulker-box-like item's stored contents. |
| [`setdamageresistant`](Skills-Mechanics-setdamageresistant) | makes an item immune to a damage-type tag. |
| [`setdamagetypecomponent`](Skills-Mechanics-setdamagetypecomponent) | overrides the damage type an item deals directly. |
| [`setdyedcolorcomponent`](Skills-Mechanics-setdyedcolorcomponent) | sets a dyeable item's color via the data-component API. |
| [`setenchantablecomponent`](Skills-Mechanics-setenchantablecomponent) | sets an item's enchantment value. |
| [`setglidercomponent`](Skills-Mechanics-setglidercomponent) | marks or unmarks an item as an elytra-like glider. |
| [`setintangibleprojectilecomponent`](Skills-Mechanics-setintangibleprojectilecomponent) | marks or unmarks a projectile as intangible. |
| [`setitemmodel`](Skills-Mechanics-setitemmodel) | overrides an item's client-side model key. |
| [`setmaxstacksize`](Skills-Mechanics-setmaxstacksize) | sets an item's max stack size. |
| [`setminattackcharge`](Skills-Mechanics-setminattackcharge) | sets the minimum windup charge for a full-charge attack. |
| [`repaircost`](Skills-Mechanics-repaircost) | sets, adds, or removes an item's anvil repair cost. |
| [`setrepairablecomponent`](Skills-Mechanics-setrepairablecomponent) | sets which materials repair an item at an anvil. |
| [`setstoredenchants`](Skills-Mechanics-setstoredenchants) | sets an enchanted book's stored enchantments. |
| [`settooltipstyle`](Skills-Mechanics-settooltipstyle) | overrides an item's tooltip resource-pack style key. |
| [`setuseremainder`](Skills-Mechanics-setuseremainder) | sets the item left behind after full use. |
| [`clearcomponent`](Skills-Mechanics-clearcomponent) | removes a given data component from an item. |


## Loot tables
Edits block/container loot as it generates (chests, dispensers, fishing), non-MythicMobs entity
death drops, and ordinary block-break drops. MythicMobs-tracked mobs are skipped, since
MythicMobs already owns loot for its own mobs. `addlootitem`/`removelootitem`/`clearlootitems`/
`getlootitems` all work transparently across [`lootGenerate`](Skills-Triggers-lootGenerate)/
[`entityLootGenerate`](Skills-Triggers-entityLootGenerate)/
[`blockDropItem`](Skills-Triggers-blockDropItem), whichever trigger a script binds to.
`rolllootable` and `marklootchest`/`unmarklootchest` support both vanilla and MythicMobs
(`DropTables:`) tables. `cancelblockbreak`/`cancelblockdrops` are the earlier-stage counterparts
for [`blockBreak`](Skills-Triggers-blockBreak), which fires before any drops exist to edit.

| Mechanic | Description |
|----------|-------------|
| [`addlootitem`](Skills-Mechanics-addlootitem) / [`addloot`](Skills-Mechanics-addloot) | adds items or Mythic drop-table rewards to pending loot or a container, with random slot placement. |
| [`removelootitem`](Skills-Mechanics-removelootitem) | removes matching items from the pending loot/drop list. |
| [`clearlootitems`](Skills-Mechanics-clearlootitems) | clears the entire pending loot/drop list. |
| [`getlootitems`](Skills-Mechanics-getlootitems) | reads the pending loot/drop list into skill variables. |
| [`rolllootable`](Skills-Mechanics-rolllootable) | rolls a named loot table on demand, independent of a trigger. |
| [`marklootchest`](Skills-Mechanics-marklootchest) | marks a container to auto-roll a table on first open, with optional respawn, per-player loot and refill rules. |
| [`unmarklootchest`](Skills-Mechanics-unmarklootchest) | removes a marklootchest marker. |
| [`getlootchest`](Skills-Mechanics-getlootchest) | reads a marked loot chest's table and time until its next refill into skill variables. |
| [`cancelblockbreak`](Skills-Mechanics-cancelblockbreak) | prevents a block from breaking at all. |
| [`cancelblockdrops`](Skills-Mechanics-cancelblockdrops) | lets a block break while suppressing its vanilla drops and/or experience. |
| [`setsystemmessage`](Skills-Mechanics-setsystemmessage) | rewrites or hides the join/quit/death message of the running event. |


## Server list
| Mechanic | Description |
|----------|-------------|
| [`servericon`](Skills-Mechanics-servericon) | sets the server-list favicon. |
| [`hidefromserverlist`](Skills-Mechanics-hidefromserverlist) | hides a player from the server-list hover. |
| [`serverlistvisibility`](Skills-Mechanics-serverlistvisibility) | globally hides the player count and hover list. |
| [`setmotd`](Skills-Mechanics-setmotd) | sets the server-list MOTD. |


## Tablist
| Mechanic | Description |
|----------|-------------|
| [`settablistheader`](Skills-Mechanics-settablistheader) | sets a player's tablist header. |
| [`overridetablist`](Skills-Mechanics-overridetablist) | temporarily replaces a player's tablist header or footer, over any open layout. |
| [`settablistfooter`](Skills-Mechanics-settablistfooter) | sets a player's tablist footer. |
| [`settablistname`](Skills-Mechanics-settablistname) | sets a player's displayed name in the tablist. |
| [`cleartablist`](Skills-Mechanics-cleartablist) | resets a player's tablist header, footer, and name. |


## Tab-complete control
Use [`commandlist`](Skills-Mechanics-commandlist) to choose the commands a player sees.
You can also hide individual paths and supply argument suggestions for commands from other
plugins. See [`hidecommand`](Skills-Mechanics-hidecommand) for the `path=` wildcard syntax.

| Mechanic | Description |
|----------|-------------|
| [`commandlist`](Skills-Mechanics-commandlist) | sets a player's command suggestions from a list variable or comma-separated paths. |
| [`hidecommand`](Skills-Mechanics-hidecommand) | hides a command or subcommand path from tab-complete. |
| [`showcommand`](Skills-Mechanics-showcommand) | reverses a `hidecommand` rule. |
| [`setargcomplete`](Skills-Mechanics-setargcomplete) | overrides tab-complete suggestions at an argument position. |


## LuckPerms
Group/permission-mutating mechanics. MythicMobs has no equivalent of its own (its `permission`
condition is read-only). Requires the [LuckPerms](https://luckperms.net/) plugin installed
alongside StarScript (soft dependency).

| Mechanic | Description |
|----------|-------------|
| [`setlpgroup`](Skills-Mechanics-setlpgroup) | sets a player's LuckPerms primary group. |
| [`addlpgroup`](Skills-Mechanics-addlpgroup) | adds a player to a LuckPerms group (secondary membership). |
| [`removelpgroup`](Skills-Mechanics-removelpgroup) | removes a player's secondary membership in a LuckPerms group. |
| [`addlppermission`](Skills-Mechanics-addlppermission) | grants (or negates) a raw LuckPerms permission node on a player, optionally temporary. |
| [`removelppermission`](Skills-Mechanics-removelppermission) | removes a raw LuckPerms permission node from a player. |


## Menus / GUI
See [Menus](Skills-Menus) for the full `Menu:` schema, [Functional
Archetypes](Skills-Menus-Archetypes) for Furnace / Anvil / Workbench / Station / Stonecutter /
Grindstone / Brewing / Loom / Cartography / Smithing / Enchanting, and [Augments &
Storage](Skills-Menus-Augments) for dynamic archetype-swapping slots and persisted free storage.

| Mechanic | Description |
|----------|-------------|
| [`openstarmenu`](Skills-Mechanics-openstarmenu) | opens a script's `Menu:` definition to a player, by script name. |
| [`inventoryview`](Skills-Mechanics-inventoryview) | reads the current inventory view's title, type, size, or viewers. |
| [`setstarmenutitle`](Skills-Mechanics-setstarmenutitle) | updates the current StarScript menu title while retaining its holder and contents. |
| `openfurnace` / `openanvil` / `openworkbench` / `openstonecutter` / `opengrindstone` / `openbrewing` / `openloom` / `opencartography` / `opensmithing` / `openenchanting` | interchangeable aliases of `openstarmenu`; the distinct names document which archetype the target script declares. Each also takes `vanilla=true` (aliases `native` / `real` / `digital`) to open the **real native station window** for that type instead of a scripted menu, including a fully-functional, persistent digital furnace/brewing stand (`fuel=` / `cookspeed=` / `brewtime=` tunable). See [Functional Archetypes](Skills-Menus-Archetypes). |


## Inventory drops
| Mechanic | Description |
|----------|-------------|
| [`dropslot`](Skills-Mechanics-dropslot) | drops selected slots from the target's main inventory, ender chest, or currently open top inventory. |


## Remote inventory viewing
| Mechanic | Description |
|----------|-------------|
| [`openplayerinventory`](Skills-Mechanics-openplayerinventory) | opens a live player inventory or an optional [offline snapshot](Skills-OfflineInventories). |
| [`openenderchest`](Skills-Mechanics-openenderchest) | opens another player's real ender chest for viewing or editing. |


## World generation
| Mechanic | Description |
|----------|-------------|
| [`worldborder`](Skills-Mechanics-worldborder) | resizes or repositions a world border. |
| [`worldload`](Skills-Mechanics-worldload) | loads or generates a world. |
| [`worldsave`](Skills-Mechanics-worldsave) | saves or unloads a world. |
| [`changebiome`](Skills-Mechanics-changebiome) | makes a real, persisted biome change across a radius, permanent or temporary. |
| [`setbiome`](Skills-Mechanics-setbiome) | alias of changebiome; supports registered profile biomes such as enchanted:plains. |
| [`setplayerbiome`](Skills-Mechanics-setplayerbiome) | a per-player biome illusion with custom fog, water, grass and foliage profiles. |
| [`refreshbiomeprofiles`](Skills-Mechanics-refreshbiomeprofiles) | refreshes client biome profiles through Paper reconfiguration without disconnecting. |
| [`reloadchunks`](Skills-Mechanics-reloadchunks) | forces chunks around a player to unload and reload. |
| [`countplayers`](Skills-Mechanics-countplayers) | counts online players in the target world, optionally filtered by a real condition string. |
| [`extendblock`](Skills-Mechanics-extendblock) | extends a run of matching blocks in a direction, placing one at the first opening found. |


## Blocks
| Mechanic | Description |
|----------|-------------|
| [`setblockform`](Skills-Mechanics-setblockform) | changes a natural water/lava generator's pending stone or cobblestone material during an inline blockForm binding; Free and Premium. |
| [`pasteschematicpreview` / `pastepreview`](Skills-Mechanics-pasteschematicpreview) | pastes a loaded schematic into the real world at its retained position and current rotation. |
| [`mapblocks`](Skills-Mechanics-mapblocks) | captures reusable block-state JSON from two corners, a StarScript region, or a WorldEdit selection. |
| [`brushableitem`](Skills-Mechanics-brushableitem) | places a suspicious sand/gravel block that drops a custom item (+ weighted extras) when brushed. |
| [`bannerlayer`](Skills-Mechanics-bannerlayer) | adds, sets, removes or clears a pattern layer on a banner block or held banner item. |
| [`containerlock`](Skills-Mechanics-containerlock) | sets, clears or reads a native container lock using a named or custom item key. |
| [`containerlid`](Skills-Mechanics-containerlid) | opens, closes, toggles or reads a container's forced lid state. |
| [`lecternpage`](Skills-Mechanics-lecternpage) | sets, advances or reads the displayed page of a lectern book. |
| [`campfirecook`](Skills-Mechanics-campfirecook) | adjusts campfire cooking and defines block-local recipes using vanilla or custom item matchers. |
| [`crafterslots`](Skills-Mechanics-crafterslots) | enables, disables, toggles or reads slots in a vanilla crafter. |


## Screens & effects
| Mechanic | Description |
|----------|-------------|
| [`showscreen`](Skills-Mechanics-showscreen) | shows the demo splash or the end credits screen to a player. |
| [`spawnfirework`](Skills-Mechanics-spawnfirework) | spawns a firework rocket entity at the target location. |


## Block state & NBT (locations)
Block-level counterparts to the item [NBT](#nbt) mechanics below. These act on the block/tile
entity at a target **location**, not an item.

| Mechanic | Description |
|----------|-------------|
| [`getblockstate`](Skills-Mechanics-getblockstate) | reads one or all BlockData states into a skill variable, with an optional explicit value type. |
| [`setblockstate`](Skills-Mechanics-setblockstate) | sets one BlockData state on a block. |
| [`mergeblockdata`](Skills-Mechanics-mergeblockdata) | merges a full blockdata string onto a block (same type only). |
| [`swapblock`](Skills-Mechanics-swapblock) | changes a block's material, translating states across the type change. |
| [`getblocknbt`](Skills-Mechanics-getblocknbt) | reads one NBT tag from a tile entity. |
| [`setblocknbt`](Skills-Mechanics-setblocknbt) | writes one NBT tag on a tile entity. |
| [`mergeblocknbt`](Skills-Mechanics-mergeblocknbt) | merges a full raw NBT compound string into a tile entity. |
| [`removeblocknbt`](Skills-Mechanics-removeblocknbt) | removes one NBT tag from a tile entity. |


## Safe teleporting

| Mechanic | Description |
| --- | --- |
| [starteleport / starteleportto](Skills-Mechanics-starteleport) | Bounded safe destination search and teleport completion results; also available as safeteleport=true on StarScript teleport lines. |

## Persistent storage
| Mechanic | Description |
|----------|-------------|
| [storagetransaction](Skills-Mechanics-storagetransaction) | Commits conditional multi-key updates together. |
| [mathstorage](Skills-Mechanics-mathstorage) | Durably adjusts or sets bounded decimal values. |
| [transferstorage](Skills-Mechanics-transferstorage) | Debits and credits two owners together. |
| [`setstorage`](Skills-Mechanics-setstorage) | writes a key-value storage entry. |
| [`getstorage`](Skills-Mechanics-getstorage) | reads a key-value storage entry into a skill variable. |
| [`removestorage`](Skills-Mechanics-removestorage) | deletes a key-value storage entry. |
| [`incrementstorage`](Skills-Mechanics-incrementstorage) | adds to or subtracts from a numeric storage entry. |


## Typed variables (SQL / MongoDB / Redis)
Three parallel, independently-scoped typed variable stores. Pick whichever backend fits your
setup, or use more than one at once. Unlike the persistent storage mechanics above (which default
to `scope=player`), these default to `scope=global` (suited to scoreboard-style stats, e.g.
`score_red`); all three also support `scope=skill` (per-casting-entity, mobs included, not just
players).

| Mechanic | Description |
|----------|-------------|
| [`setsql`](Skills-Mechanics-setsql) | sets a typed SQL-backed variable. |
| [`getsql`](Skills-Mechanics-getsql) | gets a typed SQL-backed variable. |
| [`unsetsql`](Skills-Mechanics-unsetsql) | unsets a typed SQL-backed variable. |
| [`addsql`](Skills-Mechanics-addsql) | increments a typed SQL-backed variable. |
| [`setmongo`](Skills-Mechanics-setmongo) | sets a typed Mongo-backed variable. |
| [`getmongo`](Skills-Mechanics-getmongo) | gets a typed Mongo-backed variable. |
| [`unsetmongo`](Skills-Mechanics-unsetmongo) | unsets a typed Mongo-backed variable. |
| [`addmongo`](Skills-Mechanics-addmongo) | increments a typed Mongo-backed variable. |
| [`setredis`](Skills-Mechanics-setredis) | sets a typed Redis-backed variable. |
| [`getredis`](Skills-Mechanics-getredis) | gets a typed Redis-backed variable. |
| [`unsetredis`](Skills-Mechanics-unsetredis) | unsets a typed Redis-backed variable. |
| [`addredis`](Skills-Mechanics-addredis) | increments a typed Redis-backed variable. |


## Files
| Mechanic | Description |
|----------|-------------|
| [`readjson`](Skills-Mechanics-readjson) | reads a JSON file or key. |
| [`writejson`](Skills-Mechanics-writejson) | writes a JSON file or key. |
| [`removejsonkey`](Skills-Mechanics-removejsonkey) | removes a JSON key. |
| [`readyaml`](Skills-Mechanics-readyaml) | reads a YAML file or key. |
| [`writeyaml`](Skills-Mechanics-writeyaml) | writes a YAML file or key. |
| [`removeyamlkey`](Skills-Mechanics-removeyamlkey) | removes a YAML key. |
| [`yamlkeys`](Skills-Mechanics-yamlkeys) | reads sorted YAML section keys into a skill variable as JSON text, optionally including descendants. |
| [`yamlsize`](Skills-Mechanics-yamlsize) | reads a YAML section's direct child count or a list's length into an integer skill variable. |
| [`yamllist`](Skills-Mechanics-yamllist) | reads or atomically edits typed YAML list entries using zero-based indices. |
| [`filecache`](Skills-Mechanics-filecache) | reloads a clean cached YAML/JSON document, preserving cached state after failure. |
| [`fileinfo`](Skills-Mechanics-fileinfo) | reads sandboxed file size or timestamps. |
| [`filelines`](Skills-Mechanics-filelines) | reads or counts bounded UTF-8 text lines without loading the whole file. |
| [`zipentries`](Skills-Mechanics-zipentries) | lists bounded archive contents without extracting them. |
| [`fileop`](Skills-Mechanics-fileop) | copy / move / rename / delete / mkdir / zip / unzip / write / read / list a sandboxed file or directory (off by default; needs `FileOps.Enabled`). |


## Text and collections

| Mechanic | Description |
|----------|-------------|
| [`texthash`](Skills-Mechanics-texthash) | computes an allowlisted digest of UTF-8 text. |
| [`normalizetext`](Skills-Mechanics-normalizetext) | performs Unicode normalization with optional combining-mark removal. |
| [`collection`](Skills-Mechanics-collection) | includes object/list merge with explicit deep, array, and destination behavior. |


## Statistics
| Mechanic | Description |
|----------|-------------|
| [`setstat`](Skills-Mechanics-setstat) | sets, adds, removes, or resets a player's vanilla statistic. |
| [`getstat`](Skills-Mechanics-getstat) | reads a player's vanilla statistic into a skill variable. |


## Advancements
| Mechanic | Description |
|----------|-------------|
| [`awardcriteria`](Skills-Mechanics-awardcriteria) | awards or revokes one advancement criterion for a player. |
| [`grantadvancement`](Skills-Mechanics-grantadvancement) | grants or revokes an entire advancement (all criteria) for a player. |
| [`loadadvancement`](Skills-Mechanics-loadadvancement) | registers a raw advancement JSON definition at runtime. |


## Server tick manager
| Mechanic | Description |
|----------|-------------|
| [`settickrate`](Skills-Mechanics-settickrate) | sets the server's tick rate. |
| [`setfrozen`](Skills-Mechanics-setfrozen) | freezes or unfreezes the server's tick loop. |
| [`sprintticks`](Skills-Mechanics-sprintticks) | requests the server to sprint ticks. |
| [`stepticks`](Skills-Mechanics-stepticks) | steps the game forward while frozen. |
| [`randomtickblock`](Skills-Mechanics-randomtickblock) | forces one vanilla random tick on a block. |


## Team / scoreboard
| Mechanic | Description |
|----------|-------------|
| [`createteam`](Skills-Mechanics-createteam) | registers a scoreboard team. |
| [`deleteteam`](Skills-Mechanics-deleteteam) | unregisters a scoreboard team. |
| [`teamentry`](Skills-Mechanics-teamentry) | adds or removes an entry from a team. |
| [`setteamoption`](Skills-Mechanics-setteamoption) | configures a team option. |
| [`setteamcolor`](Skills-Mechanics-setteamcolor) | sets a team color. |
| [`setteamprefix`](Skills-Mechanics-setteamprefix) | sets a team prefix. |
| [`setteamsuffix`](Skills-Mechanics-setteamsuffix) | sets a team suffix. |
| [`createobjective`](Skills-Mechanics-createobjective) | registers a scoreboard objective. |
| [`deleteobjective`](Skills-Mechanics-deleteobjective) | unregisters a scoreboard objective. |
| [`setobjectivenumberformat`](Skills-Mechanics-setobjectivenumberformat) | sets how an objective's scores are displayed. |


## Structure blocks
| Mechanic | Description |
|----------|-------------|
| [`savestructure`](Skills-Mechanics-savestructure) | captures a two-corner region into a structure template. |
| [`placestarstructure`](Skills-Mechanics-placestarstructure) | places a saved structure template. |
| [`deletestructure`](Skills-Mechanics-deletestructure) | deletes a saved structure template. |


## NBT
| Mechanic | Description |
|----------|-------------|
| [`getnbt`](Skills-Mechanics-getnbt) | reads one NBT tag on an item. |
| [`setnbt`](Skills-Mechanics-setnbt) | writes one NBT tag on an item. |
| [`removenbt`](Skills-Mechanics-removenbt) | removes one NBT tag on an item. |
| [`mergenbt`](Skills-Mechanics-mergenbt) | merges a full raw NBT compound string into an item. |
| [`getstatarray`](Skills-Mechanics-getstatarray) | reads an item's mythicmobs:stats NBT array into a flat name=value skill variable. |
| [`setstatarray`](Skills-Mechanics-setstatarray) | overwrites an item's mythicmobs:stats NBT array from a flat name=value string. |
| [`generateitem`](Skills-Mechanics-generateitem) | generates a MythicMobs item into a skill variable without giving/dropping it. |


## Per-player sidebar (FastBoard)
| Mechanic | Description |
|----------|-------------|
| [`setboardtitle`](Skills-Mechanics-setboardtitle) | sets a player's sidebar title. |
| [`setboardline`](Skills-Mechanics-setboardline) | sets one line of a player's sidebar. |
| [`clearboard`](Skills-Mechanics-clearboard) | clears a player's sidebar. |
| [`toggleboard`](Skills-Mechanics-toggleboard) | shows or hides a player's sidebar. |


## Persisted regions
| Mechanic | Description |
|----------|-------------|
| [`createregion`](Skills-Mechanics-createregion) | creates a named cuboid region. |
| [`deleteregion`](Skills-Mechanics-deleteregion) | deletes a named cuboid region. |
| [`resizeregion`](Skills-Mechanics-resizeregion) | resizes a named cuboid region. |
| [`setregionowner`](Skills-Mechanics-setregionowner) | sets a region owner. |
| [`addregionmember`](Skills-Mechanics-addregionmember) | adds a region member. |
| [`removeregionmember`](Skills-Mechanics-removeregionmember) | removes a region member. |


## Recipes
Real vanilla `Bukkit.addRecipe`/`PotionBrewer` recipe registration. These show up in the actual
crafting table/furnace/stonecutter/brewing stand/recipe book, not just StarScript's own
functional GUI regions (which fall back to real vanilla recipes automatically for Workbench/
Furnace/Stonecutter, and to StarScript's own `registerbrewingrecipe` recipes for Brewing).

| Mechanic | Description |
|----------|-------------|
| [`registercraftingrecipe`](Skills-Mechanics-registercraftingrecipe) | registers a shaped or shapeless crafting recipe. |
| [`registercookingrecipe`](Skills-Mechanics-registercookingrecipe) | registers a furnace, blasting, smoking, or campfire recipe. |
| [`registerstonecuttingrecipe`](Skills-Mechanics-registerstonecuttingrecipe) | registers a stonecutter recipe. |
| [`registersmithingrecipe`](Skills-Mechanics-registersmithingrecipe) | registers a smithing-table transform recipe. |
| [`registerbrewingrecipe`](Skills-Mechanics-registerbrewingrecipe) | registers a brewing-stand recipe. |
| [`registertransmuterecipe`](Skills-Mechanics-registertransmuterecipe) | registers a transmute recipe, for example dyeing a shulker box. |
| [`removerecipe`](Skills-Mechanics-removerecipe) | removes one recipe or every recipe. |
| [`discoverrecipe`](Skills-Mechanics-discoverrecipe) | unlocks a recipe for a player. |
| [`undiscoverrecipe`](Skills-Mechanics-undiscoverrecipe) | locks a recipe for a player. |
| [`addknowledgebookrecipe`](Skills-Mechanics-addknowledgebookrecipe) | adds a recipe to a knowledge book item. |
| [`removeknowledgebookrecipe`](Skills-Mechanics-removeknowledgebookrecipe) | removes a recipe from a knowledge book item. |
| [`updateserverrecipes`](Skills-Mechanics-updateserverrecipes) | pushes updated recipe data to clients. |
| [`updateserverresources`](Skills-Mechanics-updateserverresources) | pushes updated resource data to clients. |


## MythicEnchants
Full mechanic surface for [`MythicEnchants`](https://github.com/stelliusstudio/mythicenchants)
integration, covering enchant read/write, counters, item PDC, and introspection. Most of these
share a `slot=` config field (`hand` (default), `offhand`, `head`, `chest`, `legs`, `feet`)
selecting which equipment slot's item to act on.

| Mechanic | Description |
|----------|-------------|
| [`setanvilresult`](Skills-Mechanics-setanvilresult) | overrides the anvil's result item during an anvilPrepareMench trigger. |
| [`applymenchenchant`](Skills-Mechanics-applymenchenchant) | applies a MythicEnchants or vanilla enchantment on an item. |
| [`removemenchenchant`](Skills-Mechanics-removemenchenchant) | removes a MythicEnchants or vanilla enchantment from an item. |
| [`setmenchenchanttooltiphidden`](Skills-Mechanics-setmenchenchanttooltiphidden) | hides or shows an item's real enchantment tooltip. |
| [`copymenchenchants`](Skills-Mechanics-copymenchenchants) | copies every enchantment from one item onto another. |
| [`snapshotmenchenchants`](Skills-Mechanics-snapshotmenchenchants) | serializes an item's enchantments to a skill variable. |
| [`restoremenchenchants`](Skills-Mechanics-restoremenchenchants) | restores an item's enchantments from a prior snapshot variable. |
| [`createmenchbook`](Skills-Mechanics-createmenchbook) | creates an enchanted book carrying the given enchantments. |
| [`ensuremenchapplystate`](Skills-Mechanics-ensuremenchapplystate) | replays `ENCHANT_APPLY` for a player's items that were born already-enchanted, installing their apply-time effects. |
| [`menchenchantimmunity`](Skills-Mechanics-menchenchantimmunity) | grants or clears a temporary flag making an entity immune to MythicEnchants enchant effects. |
| [`getmenchcounter`](Skills-Mechanics-getmenchcounter) | reads a MythicEnchants player- or item-scoped counter. |
| [`addmenchcounter`](Skills-Mechanics-addmenchcounter) | adds to a MythicEnchants player- or item-scoped counter. |
| [`setmenchcounter`](Skills-Mechanics-setmenchcounter) | sets a MythicEnchants player- or item-scoped counter. |
| [`removemenchcounter`](Skills-Mechanics-removemenchcounter) | removes a MythicEnchants player- or item-scoped counter. |
| [`setmenchpdc`](Skills-Mechanics-setmenchpdc) | writes a MythicEnchants-namespaced PDC value on an item. |
| [`removemenchpdc`](Skills-Mechanics-removemenchpdc) | removes a MythicEnchants-namespaced PDC value from an item. |
| [`getmenchpdc`](Skills-Mechanics-getmenchpdc) | reads a MythicEnchants-namespaced PDC value from an item. |
| [`getmenchcustomitemid`](Skills-Mechanics-getmenchcustomitemid) | reads an item's custom-item source id into a skill variable. |
| [`getmenchenchantlist`](Skills-Mechanics-getmenchenchantlist) | writes a comma-separated enchantment id list into a skill variable. |
| [`getmenchrarity`](Skills-Mechanics-getmenchrarity) | reads an enchantment's rarity tier id into a skill variable. |
| [`getmenchreagentfor`](Skills-Mechanics-getmenchreagentfor) | reads the reagent key an item matches into a skill variable. |
| [`getmenchmythicitemtype`](Skills-Mechanics-getmenchmythicitemtype) | reads an item's backing MythicMobs internal type id into a skill variable. |
| [`resolvemenchmythicid`](Skills-Mechanics-resolvemenchmythicid) | resolves a MythicMobs item id or `mythic:` ref to its backing vanilla material. |
| [`setmenchvanillabindingcurse`](Skills-Mechanics-setmenchvanillabindingcurse) | sets or clears MythicEnchants' vanilla binding curse tracking marker on an item. |
| [`setmenchvanillavanishingcurse`](Skills-Mechanics-setmenchvanillavanishingcurse) | sets or clears MythicEnchants' vanilla vanishing curse tracking marker on an item. |
| [`getmenchanvilconfig`](Skills-Mechanics-getmenchanvilconfig) | reads a numeric anvil or grindstone config value into a skill variable. |
| [`getmenchmigrationtarget`](Skills-Mechanics-getmenchmigrationtarget) | reads an enchant's configured migration target into a skill variable. |
| [`getmenchconfig`](Skills-Mechanics-getmenchconfig) | reads a miscellaneous MythicEnchants config or debug flag into a skill variable. |
| [`setmenchdebug`](Skills-Mechanics-setmenchdebug) | toggles MythicEnchants debug logging at runtime. |
| [`getmenchtablepower`](Skills-Mechanics-getmenchtablepower) | scans a location's MythicEnchants table power into a skill variable. |
| [`rerollmenchenchantseed`](Skills-Mechanics-rerollmenchenchantseed) | rerolls a player's enchanting-table seed. |
| [`invalidatemenchtableoffers`](Skills-Mechanics-invalidatemenchtableoffers) | drops a player's cached enchanting-table offers. |


## Web and Geyser (Premium)

These mechanics are built into StarScript Premium. Enable their `Web` or `Geyser` integration
in `config.yml`; a separate StarScript addon JAR is not needed.

| Mechanics | Description |
|---|---|
| [`httprequest`, `httpdownload`, `webresult`](Addons-Web#http-mechanics) | Send HTTP requests, download files and read stored responses. |
| [`webjson`, `webencode`](Addons-Web#json-mechanics) | Work with JSON documents and encode text. |
| [`webroute`, `webrespond`, `webserverstart`](Addons-Web#incoming-http-routes) | Serve incoming requests and respond from scripts. |
| [`webhost`, `websendfile`, `websendpack`](Addons-Web#hosted-files-and-resource-packs) | Host files and deliver links or resource packs to players. |
| [`websocketopen`, `websocketsend`, `websocketclose`](Addons-Web#websocket-clients) | Connect to WebSocket servers and exchange messages. |
| [`websocketping`](Skills-Mechanics-websocketping) | initiates a bounded WebSocket control-frame heartbeat through Premium Web. |
| [`geyserform`, `geyserdata`, `geysertransfer` and client effects](Addons-Geyser#mechanics) | Send Bedrock forms, read client data, transfer players or apply supported effects through Geyser/Floodgate. |

See [Web](Addons-Web) and [Geyser](Addons-Geyser) for all mechanics, parameters and provider
requirements, or [Free and Premium](Free-and-Premium) for edition differences.

## See Also
| Page | Description |
|------|-------------|
| [`Scripts`](Skills-Scripts) | how mechanics fit into a script's `Skills:` list. |
| [`Conditions`](Skills-Conditions) | StarScript's custom conditions. |
| [`Targeters`](Skills-Targeters) | StarScript's custom targeters. |
| [Advanced Mechanics](Advanced-Mechanics) | Collections, Java reflection and inline JavaScript, with worked examples. |
| [`Extension Scripting`](Skills-extensions) | write your own mechanics in Java or JS. |

## Item queries, payments and deliveries

| Mechanic | Description |
|----------|-------------|
| [`queryitems`](Skills-Mechanics-queryitems) | Queries inventory items with recipe metadata/PDC rules and item snapshots. |
| [`itemtransaction`](Skills-Mechanics-itemtransaction) | Validates item, XP and storage currency costs together with item rewards. |
| [`queuedelivery`](Skills-Mechanics-queuedelivery) | Queues persistent item deliveries, including offline recipients and manual claims. |
| [`schedulejob`](Skills-Mechanics-queuedelivery) | Schedules a persistent named metaskill for a player. |
| [`deferredwork`](Skills-Mechanics-queuedelivery) | Manages delivery and job receipts, or schedules and manages a one-shot task with `kind=task`. |
| [`claimdelivery`](Skills-Mechanics-queuedelivery) | Claims a ready item delivery. |
