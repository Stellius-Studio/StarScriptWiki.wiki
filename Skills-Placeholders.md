## Introduction
StarScript registers its own placeholders under the `script.` prefix, usable anywhere MythicMobs
placeholders are usable (skill lines, `Conditions:`, other plugin configs) — e.g. `<script.count>`.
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
Live per-viewer client info, resolved fresh on every call — empty string if the viewer isn't a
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


## `script.storage.KEY`
Reads a live value from persistent key-value storage (see [setstorage](Skills-Mechanics-setstorage)/[getstorage](Skills-Mechanics-getstorage)) —
resolved fresh every time the placeholder is read, unlike `script.<key>` which is a fixed
per-script template.

Resolves per-viewer: if the placeholder is being resolved for a real online player, it reads
that player's personal storage; otherwise it falls back to global/shared storage.

```
<script.storage.coins>
```

This placeholder is **String-typed** — chaining a [MetaKeyword](Skills-MetaKeywords) onto it only
gives you String keywords (`.uppercase`, `.substring{from=;to=}`, `.contains{value=}`, etc.), even
if the stored value happens to look like a comma-separated list. For list operations, use
`script.storagelist.KEY` instead.


## `script.ext.NAME` (Premium)
A live value from a user-defined [Extension Scripting](Skills-extensions) placeholder (written
in Java or JavaScript) — resolved by calling that extension's handler fresh every time, just like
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
Same live storage read as `script.storage.KEY`, but declared as a **List** — splitting the stored
value on `,` (matching MythicMobs' own native list format exactly, so anything already written
via [setstorage](Skills-Mechanics-setstorage) as `a,b,c` works here with no extra escaping).
This makes MythicMobs' List [MetaKeywords](Skills-MetaKeywords) (`.sort`, `.get{index=}`, `.join`,
`.shuffle`, `.first`, `.last`, etc.) available.

```
<script.storagelist.fruits>              → apple, banana, cherry   (auto ", "-joined display)
<script.storagelist.fruits.sort>         → apple, banana, cherry   (sorted)
<script.storagelist.fruits.get{index=0}> → apple
```


## `server.<key>` — server-wide info
Player-independent server info, resolved fresh on every call — the same regardless of who's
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


## `offlineplayer.UUID_OR_NAME.name` / `.uuid` / `.var.KEY`
Looks up a player by UUID or name whether or not they're currently online. Read-only — see
[offlineplayer](Skills-Placeholders-offlineplayer) for full details, syntax, and why this isn't a
targeter.

```
<offlineplayer.<trigger.uuid>.name>
<offlineplayer.Notch.var.balance>
```

For actually affecting an offline player, see [queueskill](Skills-Mechanics-queueskill).


## `papi.PLACEHOLDER` / `papi.PLACEHOLDER.player=UUID_OR_NAME`
Resolves one [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
placeholder mid-expression — either playerless (server-scoped, e.g. `server_tps`) or scoped to a
specific player. Written **without** the surrounding `%` signs (StarScript adds them
internally, to avoid collision between PAPI's `%` delimiting and MythicMobs' own `<>`
tokenizer). Requires PlaceholderAPI installed — resolves to an empty/unchanged value otherwise
(same soft-dependency behavior as everywhere else StarScript touches PAPI).

```
<papi.server_tps>
<papi.vault_balance>
<papi.vault_balance.player=Notch>
```

Without `player=`, resolution uses whatever player the placeholder is being evaluated in context
of — which is exactly the caster/target inside a `forEach`, so a bare `<papi.vault_balance>`
already yields a different value per loop iteration without needing `player=` at all.

`player=` only accepts a **literal** UUID or name in this version — nested placeholders as the
player value (e.g. `player=<target.uuid>`) aren't supported yet.


## PlaceholderAPI equivalents
Requires PlaceholderAPI to be installed. All `script.` placeholders above are mirrored under the
`starscript` PAPI identifier, with dots replaced by underscores (PAPI's own separator
convention):

| StarScript placeholder     | PlaceholderAPI equivalent           |
|-------------------------------|---------------------------------------|
| `<script.KEY>`                  | `%starscript_KEY%` (dots → underscores) |
| `<script.count>`                | `%starscript_count%`                  |
| `<script.storage.KEY>`          | `%starscript_storage_KEY%`            |
| `<script.ext.NAME>`             | `%starscript_ext_NAME%`               |
| `<script.unixtime>`             | `%starscript_unixtime%`               |
| `<script.time>`                 | `%starscript_time%`                   |
| `<script.ping>`                 | `%starscript_ping%`                   |
| `<script.viewdistance>`         | `%starscript_viewdistance%`           |
| `<script.clienttype>`           | `%starscript_clienttype%`             |
| `<script.clientversion>`        | `%starscript_clientversion%` (requires PacketEvents) |

```
/papi parse <player> %starscript_storage_coins%
/papi parse <player> %starscript_ext_serverTps%
```


## See Also
- [setstorage](Skills-Mechanics-setstorage) / [getstorage](Skills-Mechanics-getstorage) — write/read the values `script.storage.*`/`script.storagelist.*` expose.
- [offlineplayer](Skills-Placeholders-offlineplayer) — `offlineplayer.*`'s full syntax and behavior.
- [queueskill](Skills-Mechanics-queueskill) — the way to actually affect an offline player (offlineplayer.* is read-only).
- [MetaKeywords](Skills-MetaKeywords) — the chained value-transform system (`.uppercase`, `.sort`, `.add{amount=}`, etc.) usable on these placeholders.
- [Scripts](Skills-Scripts) — the `Placeholders:` YAML section that backs `script.<key>`.
- [Extension Scripting](Skills-extensions) — write your own placeholder in Java/JS, backing `script.ext.NAME` (Premium).
