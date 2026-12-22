# Paper and Spigot

StarScript uses the same JAR and script syntax on Paper and Spigot. You do not need a separate
Spigot download or a setting to select the platform. Some features use different server hooks,
so a script can load on both platforms while observing an action at a different time.

Use **Java 25** and **MythicMobs 5.13.0 or newer**,
with a MythicMobs build that starts successfully on your exact server version. PacketEvents is
optional; install it separately for features that require it, such as client-ready triggers,
fake visuals, custom tab layouts and per-player biome visuals.

## Current version checks

The biome datapack implementation explicitly recognizes 1.21.11, 26.1
(including 26.1.1/26.1.2), 26.2 and 26.3. A declared adapter or datapack format
does not establish complete runtime coverage. This packet-feature campaign
records the exact servers checked on 2026-10-21:

| Server | Build | Current result |
| --- | --- | --- |
| Paper 1.21.11 | 132 | Passed native-client checks for optimized selection rendering/lifecycle, scale, grouped fake visuals, schematic rotation/paste/undo and StarLog previews; Free and Premium were exercised. |
| Paper 26.1.2 | 74 / e4e17fc | Passed 20/20 Premium checks and a native-client visual check: scale, optimized selection/movement, shared glow teams, grouped fake blocks, rotated NBT paste/undo and cleanup. |
| Paper 26.2 | 129 / 9240f58 | Passed 20/20 Premium checks and a native-client visual check, with the same focused coverage as 26.1.2. |
| Paper 26.3 | 147 / ddb45eb, beta | Passed 20/20 Premium checks and a native-client visual check, with the same focused coverage as 26.1.2. |
| Spigot 26.x | Not rerun | Unverified; no current clean full-stack or native-client result. |

The 26.x checks use PacketEvents **2.14.0**, standalone WorldEdit **7.4.6**
and the owned, unmodified **MythicMobs Premium 5.13.1-SNAPSHOT-c3bbd014**.
PacketEvents 2.13.0 failed to initialize on the recorded Paper 26.3 fixture;
use 2.14.0 for that pairing. FAWE 2.15.1's bundled native adapters stop at
26.1, so these runs do not establish FAWE support on 26.2 or 26.3. The prior
1.21.11 campaign used PacketEvents 2.13.0 and tested FAWE and WorldEdit in
separate runs. Its ModelEngine render check required a test-only generated
pack metadata correction.

An owned MythicMobs Premium snapshot is not a public-release or MythicMobs
Free test. StarScript Premium does not unlock MythicMobs Premium mechanics;
Mythic-resolved schematic pastes retain that separate requirement. Earlier
Spigot fixtures encountered upstream MythicMobs enable errors, so their
partial owned-feature checks are not a clean current integration result.
The three current 26.x runs passed **60/60 checks** plus native-client visual
checks, without production fixes. They do not repeat the full 1.21.11 campaign
or establish 26.x Spigot, ModelEngine or StarLog coverage.
The 32768-block FPS comparison was not repeated on 26.x.
Those 26.x checks predate native/display structure bounds and do not verify
that feature's rendered behavior on those clients.

### Structure bounds — 2026-10-22

[Packet structure bounds](Skills-Mechanics-showstructurebounds) passed focused
native-client visual checks on **Paper 1.21.11 build 132** for native outlines
and default `auto` display edges in Survival. The Survival check used 12 edges
and preserved the viewer's game mode, abilities and permissions.
An additional **37/37 bounded live checks** passed for renderer transitions,
expiry, ownership, capacity, block-entity restoration and reload cleanup.

Local-source and packet metadata encoding checks covered 1.21.11, 26.1.2,
26.2 and 26.3. Matching 26.x client visual checks have not been run for these
new renderers; the older 60/60 campaign does not establish that coverage.

## What works on both

The shared feature set includes script commands and placeholders, storage, item component
mechanics, custom menus, utility station windows, custom brewing and smithing recipes, campfire
controls, entity-state conditions, offline player-data reads and saved item arrays. Existing
mechanic names, trigger tokens, item tokens and `slot=` syntax stay the same.

Paper uses its own APIs where available. Spigot uses Bukkit APIs and StarScript's native server
adapters. These adapters do not make Paper-only APIs available to your own Java extensions or
to other plugins. Each addon still needs to support the server it runs on.

## Trigger differences


| Trigger | Paper | Spigot |
| --- | --- | --- |
| [connect](Skills-Triggers-connect) | Initial connection configuration, before there is a Bukkit player entity. | Bukkit login stage, later in the connection process. StarScript still exposes identity variables without a player target. |
| [chat](Skills-Triggers-chat) | `AsyncChatEvent`. | `AsyncPlayerChatEvent`. The same text filters and plain-text `event-message` are available. |
| [jump](Skills-Triggers-jump) | Native jump event. | Recognizes a jump from movement, jump input and the expected upward impulse, including jump boost. Unusual movement can differ. |
| [preSpawn](Skills-Triggers-preSpawn) | Early spawn attempt for the cases covered by Paper's pre-spawn event. | `CreatureSpawnEvent`, after the entity has been constructed. It covers different spawn cases and timing. |
| [entityKnockback](Skills-Triggers-entityKnockback) | Paper knockback event and cause names. | Bukkit knockback event and cause names. Scripts comparing `event-cause` need to account for the platform. |
| [elytraBoost](Skills-Triggers-elytraBoost) | Native firework-boost event; `consume=` changes that event's consumption setting. | A firework right-click while gliding. `consume=false` restores a consumed rocket on the following tick when the original hand stack still matches. |
| [armorChange](Skills-Triggers-armorChange) | Native armor-change event. | Compares equipped armor once per tick; `slot=` still filters the changed slot. |
| [deepSleep](Skills-Triggers-deepSleep) | Native deep-sleep event. | Observes a sleeping player reaching 100 sleep ticks. |
| [readyArrow](Skills-Triggers-readyArrow) | Native selection of an arrow to use. | Observes the start of **bow** use and finds an available arrow. This is not a crossbow or arrow-selection hook. |
| [stopUsingItem](Skills-Triggers-stopUsingItem) | Native item-use event; `item=` filters the used material. | Observes an item-use transition once per tick. `event-ticks` is the last sampled duration; the trigger's `item=` filter is currently not applied. |
| [entityTrackPlayer](Skills-Triggers-entityTrackPlayer) / [entityUntrackPlayer](Skills-Triggers-entityUntrackPlayer) | Native tracking events. | Compares each entity's tracking players once per tick. The first observation can report entities the player already tracks. |
| [trade](Skills-Triggers-trade) | Native villager/wandering-trader purchase event. | A nonempty merchant-result-slot click, including standalone merchant menus. It is an attempted purchase, not proof of payment. |
| [acquisition](Skills-Triggers-acquisition) | Uses the available item events, including native purchase/trade events. | Uses Bukkit item events and merchant-result clicks. Merchant purchases have the same attempt/timing limitation as `trade`. |

### Observations cannot cancel an earlier action

Spigot observes `armorChange`, `deepSleep`, `readyArrow`, `stopUsingItem`, `entityTrackPlayer`
and `entityUntrackPlayer` once per tick, and only tracks the observations requested by loaded
scripts. Changes that happen and finish between samples can be missed. An armor sample starts
with the player's current equipment; it does not announce every existing piece as newly equipped.

These Spigot observations cannot undo the action. `cancel=true` produces a warning when the
script is bound, and changing `priority=` does not turn an observation into a before-action hook.
Use them for reactions such as messages or updating state. Use a suitable cancellable action
event when you need to prevent something.

For example, this reacts to an armor change on either platform:

```yaml
HelmetChanged:
  Skills:
  - message{m="<aqua>Your helmet changed."} @self ~onArmorChange{slot=HEAD}
```

To filter stopped bow use on both platforms, test the supplied material in a condition:

```yaml
StoppedBow:
  Skills:
  - message{m="<gray>Bow use stopped."} @self ~onStopUsingItem ?stringmatches{value=<skill.var.event-item>;pattern=^BOW$}
```

On Paper, cancelling `readyArrow` rejects that arrow and can cause the server to try another
arrow, firing the event again. On Spigot, the observation cannot select or reject ammunition.
Use [shootBow](Skills-Triggers-shootBow) to act on the actual shot on either platform.
See the [Paper arrow-event documentation](https://jd.papermc.io/paper/1.21.11/com/destroystokyo/paper/event/player/PlayerReadyArrowEvent.html).

### Cancellation, priorities and completed transactions

On both platforms, `cancel=true` acts on a cancellable source event as soon as the trigger's
own filters match. It runs **before** the script's skill conditions and before any `delay=`.
An inline condition does not make this token option conditional. `ignorecancelled=true` skips
events already cancelled when your listener runs; the default is `false`. A later listener can
still cancel an event your script already saw. See [trigger options](Skills-Scripts#universal-trigger-token-options).

Async chat skills run on the main thread after the source event. The token's cancellation is
still immediate; delayed skill logic cannot go back and change the finished chat event.

On Spigot, a merchant click can fail or be cancelled after `trade` or `acquisition` runs. One
shift-click can also buy several times while producing only one click notification. Do not use
these notifications as an exact count of paid purchases or as an unconditional currency reward.

There is also a current Paper-specific `acquisition` gotcha: StarScript registers both the
purchase event and its trade subclass, so a villager purchase can dispatch it **twice at the
same requested priority**. Spigot registers the merchant click once. Avoid assuming that an
acquisition callback means exactly one new item or one completed transaction on either platform.
Furnace extraction supplies only `event-item` and `event-item-amount`; it has no item object for
`@triggereditem` on either platform.

`preSpawn` keeps a location/type/reason context on both platforms, even though Spigot's backing
event already has an entity. Paper's event **is cancellable**; its separate abort flag controls
whether further spawn attempts are abandoned. It does not cover every creature-spawn case.
See [preSpawn](Skills-Triggers-preSpawn) and the [Paper API](https://jd.papermc.io/paper/1.21.11/com/destroystokyo/paper/event/entity/PreCreatureSpawnEvent.html).

## Brewing

[registerbrewingrecipe](Skills-Mechanics-registerbrewingrecipe) works with physical brewing
stands on both platforms. Paper registers a native mix. Spigot manages custom mixes while
letting the native stand handle a cycle when the inputs also match a native recipe.

Spigot's custom-only cycles have these limits:

- Normal clicks, right-clicks and shift-clicks support custom ingredients and bottle-slot
  inputs. Dragging or hopper insertion can still be rejected by Spigot's native slot rules.
- A custom-only cycle takes 400 ticks and uses blaze-powder fuel. It fires fuel and brew events,
  spends fuel when the cycle starts, and consumes the ingredient when the brew completes.
- The saved countdown and matching inputs let a paid cycle resume after chunk unload or
  restart, once its custom recipe is registered again. Changed inputs or a removed recipe
  invalidate that cycle. Re-register recipes when the server starts.
- The client progress bar can reset for non-vanilla ingredients even while the saved custom
  countdown continues. Do not use the displayed bar as the sole completion check.
- Stands placed by code without a block-placement event are discovered within 100 ticks
  while the controller is active, about five seconds at 20 TPS.

[Brewing menu regions](Skills-Menus-Archetypes#brewing) check their script recipes first,
then fall back to registered custom mixes and the running server's native brewing recipes on
both platforms. You do not need to duplicate a registered mix in `Recipes:` just to make it
available to that fallback.

On Minecraft 26.3, virtual menu fallback still uses a 400-tick base. Virtual menus and Spigot's
custom-only simulated cycles do not reproduce native world-dependent brewing-fuel providers
or native start-event timing. Physical native cycles use the running server's own timing.

[removerecipe](Skills-Mechanics-removerecipe) removes StarScript's Spigot custom mixes by ID;
`all=true` clears those mixes too, respecting `vanillaonly=true` by namespace. On Paper, this
mechanic does **not** remove native `PotionMix` registrations. Re-registering the same custom
mix ID replaces that mix on either platform. Removing ordinary Bukkit recipes is separate
from removing Minecraft's native brewing rules.

## Smithing, menus and villager trades

With [registersmithingrecipe](Skills-Mechanics-registersmithingrecipe), `copynbt=false` returns
the configured result on Spigot through a prepare-result override. Paper uses its native recipe
behavior; the recorded Paper 1.21.11 check retained the base item's enchantments even with this
flag disabled. Test the resulting item on your Paper version if stripping base data is essential.

Utility anvil, enchanting, loom, smithing, stonecutter, grindstone, cartography and workbench
windows are available on both platforms. Spigot opens them through Bukkit menu builders.
Custom `Menu:` regions and utility furnace/brewing simulations keep their own recipe/progress
rules; opening a utility window does not make every custom region behave like a physical block.

For [addvillagertrade](Skills-Mechanics-addvillagertrade), Spigot trades with `playerlimit=` or
`totallimit=` require a normal left/right result click. Shift-click and other click modes are
rejected with an explanation. The purchase counts only after the native trade-use counter
confirms consumption on the next tick; failed or cancelled purchases do not spend a limit.
Trades without StarScript limits retain vanilla click handling. Paper uses its native trade
event rather than this result-click restriction.

## Biomes and PacketEvents

[setplayerbiome](Skills-Mechanics-setplayerbiome), fake visuals and custom tab layouts have
Spigot paths. They still require a compatible PacketEvents plugin. Custom biome profiles also
require matching client/server protocol versions and only affect chunks already sent to the
player. This is separate from changing real world biome data.

**[refreshbiomeprofiles](Skills-Mechanics-refreshbiomeprofiles) is Paper-only.** Spigot cannot
reenter connection configuration. After `/ss reload`, reconnect Spigot players to send them new
or edited visual profile definitions. Switching between profiles already sent to a player works
without a reconnect. Paper can refresh online, subject to its connection requirements; a legacy
login listener in another plugin can block that refresh.

[changebiome / setbiome](Skills-Mechanics-changebiome) changes real world data on both platforms
and does not require PacketEvents. New or edited **world** profile definitions need a full server
restart before worlds load on either platform. Client visual refresh cannot apply those changes.

## Text and server-list display

| Surface | Spigot behavior |
| --- | --- |
| Item names/lore, inventory titles and tab text | Uses native rich text to retain formatting and custom fonts. |
| StarScript chat output | Sends rich components through Spigot's chat API. Other plugins' own message mechanics use their own implementations. |
| Kick reasons, scoreboard team prefixes/suffixes and objective display text, server-list MOTD, player display-name reads | Uses legacy text. Colors survive, but arbitrary fonts, hover and click data are not guaranteed. |
| [serverlistvisibility](Skills-Mechanics-serverlistvisibility) | Removes listed players and sets maximum players to zero. It cannot promise Paper's `???` hidden-count display. |
| [hidefromserverlist](Skills-Mechanics-hidefromserverlist) | Removes the player from Bukkit's ping list; this can affect the reported online count as well as the hover sample. |
| Custom protocol/version fields in a ping | Bukkit's Spigot ping event does not expose Paper's extra fields. |
| [setobjectivenumberformat](Skills-Mechanics-setobjectivenumberformat) | Blank, fixed and styled number formats use native formats; these are separate from the objective's legacy display name. |

## Items, conditions and saved player data

Item component mechanics keep their normal names and `slot=` choices. On Spigot they write
through the running server's native component registry. A component or registry value must
exist on that Minecraft version; switching platform does not add newer Minecraft components.
Edits use a working copy and preserve unrelated components and persistent item data. Explicit
trigger slots and item variables still need a real item context, as explained in
[@triggereditem](Skills-Targeters-triggereditem).

[swinganimationcomponent](Skills-Mechanics-swinganimationcomponent) uses the old shared
animation component where available, or sets both attack and interaction animations on versions
that split it. This is a Minecraft-version difference on both platforms.

Saved item arrays use a compatible binary format on Paper and Spigot. Spigot applies the
server's item data fixing when reading older data. This does not promise that an older Minecraft
server can read items saved by a newer one. Spigot's offline player-data reads use saved player
files; unsaved changes from another plugin are not an offline snapshot.

- [clienttype](Skills-Conditions-clienttype) and `<script.clienttype>` depend on the client's
  brand message. An absent/blank brand is classified as `VANILLA`, so an early join-time result
  is not proof that a client is vanilla. Spigot tracks the brand for the current connection.
- [hasresourcepack](Skills-Conditions-hasresourcepack) on Spigot becomes true after a pack's
  `SUCCESSFULLY_LOADED` acknowledgement, not when it is offered or accepted. It tracks packs
  StarScript has observed during that connection. The state updates at `MONITOR`; a normal-priority
  callback should use `event-status` or defer a `hasresourcepack` check by one tick.
- Chat-option and entity-state conditions have Spigot equivalents. A direct condition such as
  [isjumping](Skills-Conditions-isjumping) reads current state; it is not the movement heuristic
  used by `~onJump`.
- [respawnLocation](Skills-Targeters-respawnlocation) uses Paper's validated lookup or Spigot's
  native respawn lookup without spending anchor charges. Legacy offline Spigot data can fall
  back to Bukkit's saved location until vanilla migrates it at the next login.
- [respawnAnchor](Skills-Targeters-respawnanchor) on Spigot prefers an active anchor in the
  requested world before stored history. Paper checks stored history first. This matters if
  another plugin changes spawn points without the usual event/history update.

## Other mechanic details

- [ageentity](Skills-Mechanics-ageentity): Spigot preserves a dropped item's age while locking
  and unlocking it, including an expiry set while locked. Paper keeps its native age API's
  reset behavior on unlock. `expire=` assumes the vanilla 6000-tick despawn threshold; a custom
  server despawn rate changes the actual remaining time.
- [worldborder](Skills-Mechanics-worldborder): `warningtime=` is in **ticks**. Spigot rounds up
  to whole seconds, so `warningtime=21` becomes two seconds. Paper accepts the tick value.
- [campfirecook](Skills-Mechanics-campfirecook): Spigot saves paused slot progress and restores
  it across chunk unload/restart. Use the mechanic's reported time for a paused slot rather
  than another plugin's raw cooking-total read.
- [commandlist](Skills-Mechanics-commandlist) filters visible command roots on both platforms.
  Paper can also send literal paths and proxy-only labels in the player's command tree.
  Spigot can change subcommand suggestions only when the client requests live completions.
- [hidecommand](Skills-Mechanics-hidecommand) / [setargcomplete](Skills-Mechanics-setargcomplete):
  root command visibility uses Bukkit's command-list event. Live completions use Paper's async
  event or Spigot's synchronous event. These rules change suggestions, not command permissions.
- [Java extensions](Skills-extensions) and [Java reflection](Advanced-Java): code that imports
  or calls a Paper-only class still needs a Spigot alternative. StarScript's own compatibility
  layer does not rewrite extension code or another plugin's API calls.

