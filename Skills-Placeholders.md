## Introduction
StarScript registers its own placeholders under the `script.` prefix, usable anywhere MythicMobs
placeholders are usable (skill lines, `Conditions:`, other plugin configs), e.g. `<script.count>`.
The same values are also exposed to PlaceholderAPI as `%starscript_<key>%`, for use in other
plugins that only support PAPI placeholders (scoreboards, chat formatting plugins, etc).


## `script.<key>`
Any key defined under a script's `Placeholders:` YAML section becomes available as
`<script.KEY>`. The value is a template string, itself resolved against the viewing
player/context at read time (so it can nest other placeholders).

```yaml
MyScript:
  Placeholders:
    rank.display: "<gold><skill.var.rank></gold>"
```
```
<script.rank.display>
```

Every key here is also reachable as a PlaceholderAPI **relational** placeholder,
`%rel_starscript_KEY%`: the same template string, resolved with the FIRST compared player as
`<caster.*>` and the SECOND as `<trigger.*>`:

```yaml
FriendLabel:
  Placeholders:
    friendlabel: "<trigger.name> is <caster.name>'s friend"
```
```
%rel_starscript_friendlabel%
```

See `papirel.*` below for reading another plugin's own relational placeholders from inside a
StarScript skill line (the opposite direction from this section).


## `script.count`
The number of currently-loaded StarScript scripts.

```
<script.count>
```


## `script.unixtime` / `script.time`
Current server-clock time, resolved fresh on every call.

```
<script.unixtime>   → 1786982400              (epoch seconds)
<script.time>        → 2026-08-17 09:00:00     (yyyy-MM-dd HH:mm:ss, fixed format)
```

Pairs with [timecompare](Skills-Conditions-timecompare) for expiry/cooldown checks against a
stored timestamp.


## `script.ping` / `script.viewdistance` / `script.clienttype` / `script.clientversion`
Live per-viewer client info, resolved fresh on every call; empty string if the viewer isn't a
real connected player. `script.clientversion` additionally requires
[PacketEvents](https://www.spigotmc.org/resources/packetevents.80279/) installed (empty
otherwise).

```
<script.ping>            → 42                (round-trip ms)
<script.viewdistance>    → 12                (client-configured view distance, in chunks)
<script.clienttype>      → FABRIC             (VANILLA/FORGE/FABRIC/NEOFORGE/OTHER)
<script.clientversion>   → 1.21.11            (requires PacketEvents)
```

See [ping](Skills-Conditions-ping) / [viewdistance](Skills-Conditions-viewdistance) / [clienttype](Skills-Conditions-clienttype) / [clientversion](Skills-Conditions-clientversion)
for the condition equivalents.

On Spigot, the brand behind `script.clienttype` is recorded when the client sends it. An
absent/blank brand is classified as `VANILLA` on either platform, so an early join-time value
is not confirmation of a vanilla client. See [Paper and Spigot](Paper-and-Spigot#items-conditions-and-saved-player-data).


## `script.itemexists.NAME`
True/false: whether `NAME` is a registered MythicMobs item's internal name (the same lookup
`giveitem`/`generateitem` use).

```
<script.itemexists.IronIngot>   → true
```


## `script.storage.KEY`
Reads a live value from persistent key-value storage (see [setstorage](Skills-Mechanics-setstorage)/[getstorage](Skills-Mechanics-getstorage)),
resolved fresh every time the placeholder is read, unlike `script.<key>` which is a fixed
per-script template.

Resolves per-viewer: if the placeholder is being resolved for a real online player, it reads
that player's personal storage; otherwise it falls back to global/shared storage.

```
<script.storage.coins>
```

This placeholder is **String-typed**: chaining a [MetaKeyword](Skills-MetaKeywords) onto it only
gives you String keywords (`.uppercase`, `.substring{from=;to=}`, `.contains{value=}`, etc.), even
if the stored value happens to look like a comma-separated list. For list operations, use
`script.storagelist.KEY` instead.


## `script.ext.NAME` (Premium)
A live value from a user-defined [Extension Scripting](Skills-extensions) placeholder (written
in Java or JavaScript), resolved by calling that extension's handler fresh every time, just like
`script.storage.KEY`.

```yaml
# In an extension's Java/JS:
# @ScriptedExtension(name = "serverTps", type = ExtensionType.PLACEHOLDER)
# registerPlaceholder("serverTps", ctx => ...)
```
```
<script.ext.serverTps>
```

On Free builds this always resolves to MythicMobs' undefined-value sentinel, since extensions
(including their placeholders) don't register at all outside Premium.


## `script.storagelist.KEY`
Same live storage read as `script.storage.KEY`, but declared as a **List**, splitting the stored
value on `,` (matching MythicMobs' own native list format exactly, so anything already written
via [setstorage](Skills-Mechanics-setstorage) as `a,b,c` works here with no extra escaping).
This makes MythicMobs' List [MetaKeywords](Skills-MetaKeywords) (`.sort`, `.get{index=}`, `.join`,
`.shuffle`, `.first`, `.last`, etc.) available.

```
<script.storagelist.fruits>              → apple, banana, cherry   (auto ", "-joined display)
<script.storagelist.fruits.sort>         → apple, banana, cherry   (sorted)
<script.storagelist.fruits.get{index=0}> → apple
```


## `server.<key>`: server-wide info
Player-independent server info, resolved fresh on every call, the same regardless of who's
viewing.

```
<server.banlist>       → Steve,Alex             (comma-joined banned player names)
<server.ops>           → Steve                  (comma-joined op'd player names)
<server.whitelist>     → Steve,Alex,Notch       (comma-joined whitelisted player names)
<server.slots>         → 20                     (configured max player count)
<server.playercount>   → 7                      (current online player count)
<server.motd>          → A Minecraft Server      (the current MOTD, dynamic if set via setmotd, else server.properties)
<server.simdist>       → 10                     (simulation distance, from the viewer's world if any, else the main world)
```

### `server.knownplayers`: every player who has ever joined
`Bukkit.getOfflinePlayers()`, as a **List**. Bare form yields UUID strings; add `.names` for
names. Large on an established server, so filter/slice with the usual list sub-args.

```
<server.knownplayers>         → 0c1e...,7f3a...,...   (UUID strings)
<server.knownplayers.names>   → Steve,Alex,Notch
<server.knownplayers.size>    → 148
```


## `data.<kind>`: numeric limits & Minecraft constants
Constant limits, resolved fresh. Two families:

**Type ranges**: `data.max.TYPE` / `data.min.TYPE` for `byte`, `short`, `int`, `long`, `float`,
`double` (the Java `MIN_VALUE`/`MAX_VALUE` pair; `float`/`double` min is `-MAX_VALUE`, the most
negative finite value). Handy for clamps and "set to max" idioms.

**Server limits**: `data.limit.KIND`:

```
<data.max.int>              → 2147483647
<data.min.long>             → -9223372036854775808
<data.limit.tps>            → 20                (the target tick rate)
<data.limit.playerslots>    → 20                (Bukkit.getMaxPlayers())
<data.limit.viewdistance>   → 10
<data.limit.simdist>        → 10
<data.limit.monsters>       → 70                (per-world monster spawn cap)
<data.limit.animals>        → 10
<data.limit.wateranimals>   → 5
<data.limit.ambient>        → 15
```


## `<script.loc.death>` / `.respawn` / `.lastseen`: stored locations
Location read-backs that survive relog (read from playerdata when the player is offline).
Resolves the current entity by default; add a `player=NAME` segment to target someone else,
online or offline.

```
<script.loc.death>              → world,120,64,-88      (last death location, or "" if none)
<script.loc.respawn>            → world,10,70,10        (bed / anchor / world-spawn fallback)
<script.loc.lastseen>           → world_nether,4,80,4   (live location if online, else last-logged position)
<script.loc.death.player=Steve> → world,120,64,-88
```

Format is `world,blockX,y,blockZ`. Available identically as an MInst (MythicEnchants) placeholder,
since both resolve through MythicMobs' placeholder manager.


## `<script.stuckarrows>`: arrows in the body
The current entity's `LivingEntity#getArrowsInBody()` (`"0"` if not a living entity). Set it with
[`setstuckarrows`](Skills-Mechanics-setstuckarrows).

```
<script.stuckarrows>   → 3
```


## `offlineplayer.UUID_OR_NAME.name` / `.uuid` / `.var.KEY`
Looks up a player by UUID or name whether or not they're currently online. Read-only; see
[offlineplayer](Skills-Placeholders-offlineplayer) for full details, syntax, and why this isn't a
targeter.

```
<offlineplayer.<trigger.uuid>.name>
<offlineplayer.Notch.var.balance>
```

For actually affecting an offline player, see [queueskill](Skills-Mechanics-queueskill).


## `lpprefix` / `lpsuffix` / `lpprimarygroup` / `lpmeta.KEY` (LuckPerms)
Registered per entity-scope, the same way MythicMobs registers its own built-ins like
`<caster.health>`, so `<caster.lpprefix>`, `<target.lpprefix>`, `<trigger.lpprefix>`,
`<parent.lpprefix>`, and `<owner.lpprefix>` all resolve directly, no `script.` prefix needed.
Empty string if the scoped entity isn't a real online player, or has no value set.

```
<caster.lpprefix>          → [VIP]
<target.lpsuffix>
<caster.lpprimarygroup>    → vip
<caster.lpmeta.rank-weight>
```

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency); empty string for all of these otherwise.


## `papi.PLACEHOLDER` / `papi.PLACEHOLDER.player=UUID_OR_NAME`
Resolves one [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
placeholder mid-expression, either playerless (server-scoped, e.g. `server_tps`) or scoped to a
specific player. Written **without** the surrounding `%` signs (StarScript adds them
internally, to avoid collision between PAPI's `%` delimiting and MythicMobs' own `<>`
tokenizer). Requires PlaceholderAPI installed; resolves to an empty/unchanged value otherwise
(same soft-dependency behavior as everywhere else StarScript touches PAPI).

```
<papi.server_tps>
<papi.vault_balance>
<papi.vault_balance.player=Notch>
```

Without `player=`, resolution uses whatever player the placeholder is being evaluated in context
of, which is exactly the caster/target inside a `forEach`, so a bare `<papi.vault_balance>`
already yields a different value per loop iteration without needing `player=` at all.

`player=` only accepts a **literal** UUID or name in this version; nested placeholders as the
player value (e.g. `player=<target.uuid>`) aren't supported yet.


## `papirel.PLACEHOLDER.player1=UUID_OR_NAME.player2=UUID_OR_NAME`
Resolves a PlaceholderAPI **relational** placeholder: PAPI's `%rel_expansion_params%` form,
used by plugins whose value depends on a comparison between two players (a friends list, a
relationship-scoped RP nickname, etc), rather than one. Genuinely different from `papi.*` above:
`papi.*` can never invoke a relational expansion, since PAPI keys relational values off a pair of
players, not a single one.

Written the same way as `papi.*`: no surrounding `%`, and no `rel_` prefix (added internally).
Both players must resolve to a real **online** player; PAPI's relational API has no
offline-player form at all.

```
<papirel.friends.player1=Steve.player2=Alex>
<caster.papirel.friends.player2=Alex>
```

`player1=` defaults to whatever player the placeholder is being evaluated in context of (same
fallback `papi.*` uses for its own `player=`), so the second form above reads as "this
relational value between the caster and Alex." `player2=` has no such fallback and must always
be given explicitly; a relational placeholder is meaningless without a second party.


## PlaceholderAPI equivalents
Requires PlaceholderAPI to be installed. All `script.` placeholders above are mirrored under the
`starscript` PAPI identifier, with dots replaced by underscores (PAPI's own separator
convention):

| StarScript placeholder     | PlaceholderAPI equivalent           |
|-------------------------------|---------------------------------------|
| `<script.KEY>`                  | `%starscript_KEY%` (dots → underscores) |
| `<script.count>`                | `%starscript_count%`                  |
| `<script.itemexists.NAME>`      | `%starscript_itemexists_NAME%`        |
| `<script.storage.KEY>`          | `%starscript_storage_KEY%`            |
| `<script.ext.NAME>`             | `%starscript_ext_NAME%`               |
| `<script.unixtime>`             | `%starscript_unixtime%`               |
| `<script.time>`                 | `%starscript_time%`                   |
| `<script.ping>`                 | `%starscript_ping%`                   |
| `<script.viewdistance>`         | `%starscript_viewdistance%`           |
| `<script.clienttype>`           | `%starscript_clienttype%`             |
| `<script.clientversion>`        | `%starscript_clientversion%` (requires PacketEvents) |
| `<script.KEY>` (relational)     | `%rel_starscript_KEY%`, see `script.<key>` above     |

```
/papi parse <player> %starscript_storage_coins%
/papi parse <player> %starscript_ext_serverTps%
```


## Web and Geyser (Premium)

The built-in Web and Geyser integrations keep their existing placeholder names, including
the `addon.starscript` prefix. No separate StarScript addon JAR is required. They register
only when the corresponding integration is enabled on Premium.

| Placeholder | Purpose |
|---|---|
| [`<addon.starscript.web.status>`](Addons-Web#placeholders) | Selected HTTP response status. |
| [`<addon.starscript.web.body>`](Addons-Web#placeholders) | Selected HTTP response body. |
| [`<addon.starscript.web.server.running>`](Addons-Web#placeholders) | Whether the incoming HTTP listener is running. |
| [`<addon.starscript.geyser_device>`](Addons-Geyser#placeholders) | The player's reported Bedrock device. |
| [`<addon.starscript.geyser_input>`](Addons-Geyser#placeholders) | The player's reported Bedrock input mode. |

For PlaceholderAPI, examples are `%starscript_addon_starscript_web_status%` and
`%starscript_addon_starscript_geyser_device%`. See [Web placeholders](Addons-Web#placeholders)
and [Geyser placeholders](Addons-Geyser#placeholders) for all fields and unavailable-data behavior.

## See Also
- [setstorage](Skills-Mechanics-setstorage) / [getstorage](Skills-Mechanics-getstorage): write/read the values `script.storage.*`/`script.storagelist.*` expose.
- [offlineplayer](Skills-Placeholders-offlineplayer): `offlineplayer.*`'s full syntax and behavior.
- [queueskill](Skills-Mechanics-queueskill): the way to actually affect an offline player (offlineplayer.* is read-only).
- [MetaKeywords](Skills-MetaKeywords): the chained value-transform system (`.uppercase`, `.sort`, `.add{amount=}`, etc.) usable on these placeholders.
- [Scripts](Skills-Scripts): the `Placeholders:` YAML section that backs `script.<key>`.
- [Extension Scripting](Skills-extensions): write your own placeholder in Java/JS, backing `script.ext.NAME` (Premium).
- [islpgroup](Skills-Conditions-islpgroup) / [haslpmeta](Skills-Conditions-haslpmeta): condition equivalents for the LuckPerms placeholders above.
- [setlpgroup](Skills-Mechanics-setlpgroup) / [addlpgroup](Skills-Mechanics-addlpgroup) / [addlppermission](Skills-Mechanics-addlppermission): mutate the LuckPerms state these placeholders read.

## Delivery and job receipts

[`<script.work.ID.status>`](Skills-Placeholders-work) and related fields expose per-player
receipt status, due time, remaining seconds and attempt count. `<script.work.count>`
counts pending and ready work.

## Skill values from inventory, combat, and NPC interactions

Use `<skill.var.NAME>` for the skill variables listed with [inventory clicks](Skills-Triggers-inventoryClick), [inventory drags](Skills-Triggers-inventoryDrag), [interactions](Skills-Triggers-interact), [Bukkit damage](Skills-Triggers-damaged), and [NPC interactions](Skills-Triggers-npcInteract). [Named tasks](Skills-Mechanics-skilltask), [flags](Skills-Mechanics-scriptflag) and [loops](Skills-Mechanics-iterateskill) each list their result and callback variables. A value may be absent if the event has no corresponding entity, block, or inventory.

In a [StatBonus](Skills-Menus-StatBonus) menu's title, `<statbonus.owner>` is the slot owner's name. Slot conditions can read `$stat-bonus-item` and `<skill.var.stat-bonus-slot>`.
