## Description
Layouts can live in pack `tablist/` files or a script's `Tablist:` section alongside `Skills:` and `Menu:`. They describe a per-viewer player
list with header/footer text, a layout schema, static slots, and player sections. It uses
PacketEvents synthetic entries and does not create entities or change the players' world visibility.

Available on Paper and Spigot. Spigot controls listing through packets and preserves rich tab
text through native components. This is separate from server-list ping visibility and its
platform limits. See [Paper and Spigot](Paper-and-Spigot#text-and-server-list-display).

Requires PacketEvents. Layouts which replace the player list need Java clients on **1.21.4 or newer**.
**No resource pack is needed**; only custom icons use one. Exported icon packs target
**Java 1.21.11, resource-pack format 75**. Adapt pack metadata for other client versions before
distributing it. Tablist entries are not clickable inventory slots.

## Quick start
A header and footer are enough. The normal player list stays as it is:

```yaml
simple_tablist:
  Header: '<gold>My Neat Server'
  Footer: '<papi.server_tps_1> - Welcome <caster.name>! - <papi.player_ping>ms'
  Update: 40
```

Add `Slots` without a `Schema` to choose what each row says. The list grows and shrinks with the
number of players, like the vanilla one:

```yaml
ping_tablist:
  Header: '<gold>My Neat Server'
  Slots:
    P:
      Players: '@onlineplayers'
      Display: '<target.name><right><gray><papi.player_ping>ms'
```

Save either one in any `.yml` file inside a `tablist/` folder and open it with `opentablist{name=simple_tablist}`.
Add a `Schema` when you want a fixed grid. To change a header or footer for a while without
switching layouts, use [overridetablist](Skills-Mechanics-overridetablist).

## Opening and closing
```yaml
OpenServerTab:
  Skills:
  - opentablist{name=ServerTab} @self

RestoreServerTab:
  Skills:
  - closetablist @self

ExportServerTabIcons:
  Skills:
  - exporttablistpack{name=ServerTab}
```

`opentablist` aliases: `showtablist`, `settablist`. `closetablist` alias: `hidetablist`.
The `name` identifies a standalone layout or a script containing a valid `Tablist:` section. The target player is
the viewer; without a targeter the caster is used. `exporttablistpack` needs no player target.
`name` accepts Mythic and PAPI placeholders, resolved when the mechanic runs. For
`opentablist`, PAPI and Mythic target context use the targeted viewer; Mythic caster/trigger
context comes from the opening skill. For `exporttablistpack`, PAPI uses the player caster,
or a playerless context when the caster is not a player. The result must name a loaded layout.

Every player has their own active layout and rendering session. Two players can open the same
layout and see different conditions, text, icons, nearby players, and sorting, or use entirely
different layouts. Opening, switching, or closing a layout affects only the targeted viewer.
Condition, targeter, and placeholder evaluators are separate for each session; the YAML
definitions and exported icon assets can be reused by everyone.

Use `opentablist{name=PackTimeTab} @trigger` for the player invoking a command or triggering an
event, or `@self` for a player caster. `@onlineplayers` explicitly opens an independent session
for each selected player. A slot's `Players: '@onlineplayers'` chooses the rows inside its
viewer's tablist; it does not open the layout for anyone else. `closetablist @trigger` restores
only that player's previous view.

One layout owns a viewer's tablist at a time. Closing it removes the synthetic entries and
restores the previously listed real players and header/footer. `cleartablist` closes the layout
and then clears the normal tablist overrides. Reloading StarScript closes active layouts;
reopen them with a skill afterward. Use a join/player-ready script to activate one on login.
Do not run another full tablist manager or `setfaketablistentry` entries alongside this layout.

## Pack files and reusable slots
Store layouts and reusable slots separately:

```text
plugins/MythicMobs/packs/survival/
  tablist/
    layouts.yml
    icons/
      time_day.png
      time_dusk.png
      time_night.png
      time_dawn.png
  tabslot/
    time.yml
```

StarScript recursively reads `.yml` and `.yaml` from `tablist/` and `tabslot/` in every loaded
Mythic pack, including the base `plugins/MythicMobs/` folder. The corresponding `Scripts/tablist/`
and `Scripts/tabslot/` directories also work. For files owned by StarScript, use
`plugins/StarScript/tablist/`, `tabslot/`, or the matching directories under its lowercase
`scripts/` folder. Files starting with `-` are skipped. These definitions are not scripts and
do not consume script capacity. Reload StarScript after editing definitions or adding assets.

File names are up to you, and each folder can hold any number of files. In this example,
`tablist/layouts.yml` contains named layouts directly, with no enclosing `Tablist:` field:

```yaml
tablist_name:
  Header: '<gold>Stellius In-Dev'
  Footer: '<gray>Finder is Incredible'
  Update: 20
  Schema:
  - 'h h h'
  - '. T .'
  - 'h h h'
  Slots:
  - T: time_slot
  - h: header_slot
```

`tabslot/time.yml` contains named slots:

```yaml
header_slot:
  Display: '<blue>----------------'
  Align: CENTER
  Icon: blue

time_slot:
  Conditions:
  - dusk slot time_dusk
  - night slot time_night
  - dawn slot time_dawn
  Icon: time_day
  Display: '<yellow><world.time>'

time_dusk:
  Icon: time_dusk
  Display: '<#FFD700><world.time>'

time_night:
  Icon: time_night
  Display: '<#000080><world.time>'

time_dawn:
  Icon: /plugins/MythicMobs/packs/survival/tablist/icons/time_dawn
  Display: '<#FFB6C1><world.time>'
```

Supply the four PNGs before exporting or opening this example. `Icon: time_day` finds the
pack's PNG recursively, including `tablist/icons/time_day.png`. Paths beginning with `/`
start at the server directory; the `.png` extension is optional. This also allows an explicit
path such as `/plugins/MythicMobs/packs/survival/script/tablist/time_dawn` outside the scanned folders.

Both `Slots: {T: time_slot, h: header_slot}` and the list-of-mappings form above work. References
can be mixed with inline slot definitions, including inside an existing script's `Tablist:`.
`Display` aliases `Text`; when both are present, `Text` wins.

Open with `opentablist{name=tablist_name}` or `opentablist{name=survival:tablist_name}`.
The prefix is the Mythic pack key; use `base` for the base pack and `starscript` for StarScript's
own files. Bare layout names must be unique across packs. An existing script of the same name
with a valid `Tablist:` keeps priority. Slot references look in their own pack first, then
accept a globally unique name; `T: survival:time_slot` explicitly selects a pack. Slots referenced
from another pack retain their source pack's local condition references and static PNG lookup.

## Conditional slots
Each `Conditions` entry has the form `CONDITION slot SLOT_NAME`. Conditions run against the viewer
on every `Update`. The first matching entry replaces the entire slot definition for that refresh,
including text, icon, player targeter, sorting, and alignment. The replacement occupies the same
schema positions. It does not inherit omitted fields from the original. If no condition matches,
the current definition supplies the display. Each refresh starts from the layout's original slot.

The shortcuts `day`, `dusk`, `night`, and `dawn` use the viewer's world time:

| Condition | World ticks, inclusive |
|-----------|------------------------|
| `day` | `0-11999` |
| `dusk` | `12000-12999` |
| `night` | `13000-22999` |
| `dawn` | `23000-23999` |

Other expressions use Mythic's caster-condition evaluator, for example
`haspermission{p=starscript.vip} slot vip_slot`. Supply the condition without another Mythic
outcome such as `true`, `cast`, or `cancel`; `slot NAME` is the outcome here. Replacement slots
may have their own conditions. Unknown references, reference cycles, and chains over 64 named
slots are rejected. These rules only select display definitions and do not cast skills.

## Layout fields
| Field | Meaning | Default |
|-------|---------|---------|
| `Header`, `Footer` | MiniMessage text, with live Mythic and external placeholders. | Empty. |
| `Update` | Ticks between player selection, sorting, and placeholder updates. | `20` |
| `Width` | Least text width per entry in default-font pixels. Longer text widens every column. | `160` with a `Schema`, otherwise as wide as the longest entry. |
| `RequirePack` | `true` shows icons only to clients which loaded this layout's exported pack; others see the same rows without them. `false` always sends the icons, which show as boxes on clients without the pack. | `true` |
| `Schema` | Visual rows of whitespace-separated tokens or YAML token lists. Supports 1-4 columns and 1-20 rows. `.` reserves an empty entry. | None: the list sizes itself. |
| `Slots` | Map or list of mappings from schema tokens to inline definitions or reusable slot names. | None: the normal player list stays. Required with a `Schema`. |
| `Icons` | Optional named glyph/PNG mappings. Pack PNGs are also discovered automatically. | Empty. |

## Without a schema
Slots appear in the order they are written. A static slot takes one entry and a `Players` slot takes one
entry per matched player, up to 80 entries in total. `Overflow` applies when they do not all fit. The client
wraps the list into columns of up to 20 rows, as it does for the vanilla list. There are no filler rows,
so no placeholder heads or ping symbols for empty positions.

## Schema columns
Each token in a row is one column. Use either whitespace-separated rows:

```yaml
Schema:
- 'h h h'
- 'S T P'
- 'W W W'
- '. W .'
```

Or equivalent YAML lists:

```yaml
Schema:
- [h, h, h]
- [S, T, P]
- [W, W, W]
- ['.', W, '.']
```

Both forms use visual row order: left to right, then top to bottom. All rows must have the
same number of columns; use `.` for an empty cell. Any rectangular schema with 1-4 columns
and 1-20 rows is accepted. Inline slots and reusable `tabslot/` references work in every column.

Minecraft wraps its tablist according to the number of listed entries. StarScript adds blank
entries below each column when needed to preserve a short schema's requested column count.
The configured content stays at the top of each column. Padding does not add player-section
capacity or change overflow counts.

| Schema columns | Minimum rendered rows per column |
|----------------|----------------------------------|
| 1 | 1 |
| 2 | 11 |
| 3 | 14 |
| 4 | 16 |

For example, the four-row, three-column schema above renders with ten additional blank rows
under each column. Schemas already at or above the minimum keep their configured height.
The rendered layout never exceeds 80 entries or 20 rows. Padding remains part of the native
tablist, so its background and row spacing remain visible. With the generated resource pack
loaded, unused heads are covered by a dark square and decorative rows have no ping indicator.
Real player rows retain their ping indicator, including when they use a custom icon. Minecraft
has no per-row head visibility flag, so the head cover is an opaque mask rather than transparent
space. Without the pack, default heads and the unknown-ping symbol remain visible.

The generated pack makes `minecraft:icon/ping_unknown` transparent. This also affects other
tablist entries using that sprite while the pack is loaded; the five normal ping sprites are
unchanged. Export and send the updated pack after upgrading an existing layout.
A nine-column schema cannot be displayed literally; arrange its content within four columns.

## Slot fields
| Field | Meaning | Default |
|-------|---------|---------|
| `Text`, `Display` | Entry text. MiniMessage and placeholders are evaluated each refresh. `<right>` pushes the rest of the text to the right edge. | `<displayname>` for player sections, otherwise empty. |
| `Conditions` | Ordered `CONDITION slot SLOT_NAME` replacements, evaluated against the viewer. | None. |
| `Players` | Quoted Mythic entity targeter, filtered to visible online players. Custom registered targeters work here too. | Static entry. |
| `Sort` | One sort string or a list of tie-breakers. | `ALPHA` |
| `ExcludeSections` | Earlier `Slots` entries whose matched players should be excluded, including their overflowed players. | None. |
| `Overflow` | Replaces the last position when the section has too many players. `<count>` includes everyone omitted by the indicator. Empty text disables the indicator. | `... and <count> more.` |
| `Align` | `LEFT`, `CENTER`, or `RIGHT`. Text is aligned within the column; icons remain at the left. Ignored for text containing `<right>`. | `LEFT` |
| `Icon` | `player`, an icon-map key, a discovered PNG name, a server-root-relative PNG path, a named MiniMessage color, a hex color, or a placeholder returning a loaded icon. `none` adds no custom glyph. | `player` for player sections, otherwise `none`. |

Repeated static tokens repeat their content. Repeated player-section tokens share one targeter
result, filled left to right and top to bottom. Empty player positions stay reserved. Targeters
see the viewer as caster/trigger, with a fresh synchronous context on every update. Non-player
results and players hidden from the viewer are discarded. No skill-local variables from the
original opening cast are retained.

`<player>` inserts the raw account name, `<nickname>` inserts display-name text without colors,
and `<displayname>` preserves the display-name component. In a player row these refer to that
row's player; in static/header/footer text they refer to the viewer. Mythic placeholder entity
context and PAPI context follow the same rule; caster context remains the viewer.
`<world.time>` returns that player's world time as ticks from 0 to 23999, and updates live.

| Sort | Behavior |
|------|----------|
| `DISTANCE` | Nearest first. Other worlds tie at infinite distance and use the next sort rule. |
| `ALPHA` | Account name, case-insensitive. |
| `GROUP` | Highest inherited LuckPerms group weight first. Without LuckPerms, players tie. |
| `SCORE:objective` | Highest score first, from the viewer's scoreboard. Missing/unset scores count as zero. |

Append `:ASC` or `:DESC` to choose direction, for example `SCORE:kills:DESC`.
Account name and UUID provide stable final tie-breakers. Example: `Sort: [DISTANCE, GROUP, ALPHA]`.

## Mythic and PlaceholderAPI placeholders
`Header`, `Footer`, `Text`/`Display`, `Overflow`, and `Icon` support both Mythic placeholders
and PlaceholderAPI placeholders. They resolve again on every `Update`, independently for
each viewer. You can mix the syntaxes in one field:

```yaml
Header: '<gold>Welcome <caster.name>'
Footer: '<gray>Online: %server_online% | Your ping: <script.ping>ms'
Slots:
  W:
    Players: '@onlineplayers'
    Display: '%luckperms_prefix%<target.name> <gray>%player_ping%ms'
    Icon: '<placeholder.tab_icon>'
```

`<caster.*>`, `<target.*>`, custom Mythic `<placeholder.NAME>`, and StarScript `<script.NAME>`
use Mythic's placeholder engine. `%expansion_parameter%` uses PlaceholderAPI. The example's
`tab_icon` must be defined on your server and return a loaded icon name; a PAPI placeholder
returning that same name works in `Icon` too.

| Context during refresh | Player used |
|------------------------|-------------|
| Mythic `<caster.*>` / `<trigger.*>` | Viewer. |
| Mythic `<target.*>`, `<script.ping>`, and normal PAPI in a player row | Row's player. |
| Normal PAPI/Mythic target context in static slots, headers, footers, and overflow indicators | Viewer. |
| PAPI relational `%rel_expansion_parameter%` | First player: viewer. Second player: row's player, or viewer for static/header/footer/overflow text. |

Mythic resolves first, followed by normal PAPI and relational PAPI, then display formatting.
MiniMessage and legacy `&a`/`&l`/`&r` or section-sign color codes returned by expansions are
accepted in display text. Hex forms such as `&#33ccff` and `&x&3&3&c&c&f&f` also work.
Existing MiniMessage tag arguments are preserved. `Icon` and mechanic `name` results are
identifiers, so return an icon/layout name without display formatting.

PlaceholderAPI is optional. Its expansions and any plugins they depend on must be enabled;
unavailable placeholders are left unresolved. See the
[PlaceholderAPI setup guide](https://wiki.placeholderapi.com/developers/using-placeholderapi/#setting-placeholders-in-your-plugin)
for expansion requirements and [Mythic's placeholder reference](https://wiki.mythiccraft.io/mythicmobs/Skills/Placeholders)
for supported scopes and custom placeholders. Use `<papi.EXPANSION_PARAMETER>` to read PAPI
inside a Mythic placeholder expression or condition that expects Mythic placeholder syntax;
see [StarScript placeholders](Skills-Placeholders).

The schema and named slot references are loaded from YAML. Placeholder-based mechanic names
select a layout when opened; they do not automatically switch the whole layout on later
refreshes. Use slot `Conditions` for live changes within a layout, or cast `opentablist` again
to select a different one.

## Resource-pack icons
```yaml
Tablist:
  # Header, Schema, Slots, etc. omitted here.
  Icons:
    logo:
      File: icons/stellius_logo.png
      Height: 8
      Ascent: 7
    tps_good:
      File: icons/tps_good.png
    tps_bad:
      File: icons/tps_bad.png
    existing_pack_icon:
      Font: my_pack:icons
      Glyph: "\uE020"
      Width: 8
  Slots:
    S:
      Text: '<blue><bold>Stellius'
      Icon: logo
    T:
      Text: '<placeholder.tps>'
      Icon: '<placeholder.tps-file>'
```

For this example, configure your Mythic placeholders so `tps-file` returns `tps_good` or
`tps_bad`. The placeholder is resolved each update, then looked up in the loaded icon mappings.
The owning pack's scanned PNGs are included automatically, so placeholders can also return
`time_day`, `icons/time_day`, or the PNG's server-root-relative path. A mapping's
literal `File` value is accepted with or without `.png`. The renderer does not open arbitrary new
file paths returned by placeholders. Unknown icons produce a warning and no custom glyph.

PNG names resolve in the owning pack first, then across loaded packs if the name is unique.
Use a path relative to the pack's `tablist/` folder to disambiguate repeated basenames, or
`survival:icons/time_day` for a static reference into a specific pack. Static references to
other packs' PNGs are included when used. To select additional external assets dynamically,
declare their possible results in `Icons`.

`File` without a root prefix is relative to `plugins/StarScript/`. Paths starting with `/`
or `plugins/` are relative to the server directory, including files in other plugins' pack
directories. A missing `.png` extension is added. Files must stay inside the server directory,
including after symbolic-link resolution. Supported files are PNGs up to 1024x1024 and 4 MiB
each, with at most 128 distinct icons and 16 MiB of source images per layout. Aliases for the
same discovered image share one exported asset.

`Height` defaults to 8 and `Ascent` to 7. `Font`/`Glyph` references an existing pack's single
character; `Width` supplies its advance for alignment. Existing fonts/assets are not copied.
Named colors such as `blue` and hex colors such as `#3366ff` tint a generated white-square glyph.
They do not tint a player's actual skin. Player icons inherit the selected player's skin and ping.

On first open, or when `exporttablistpack` runs, StarScript writes a ZIP to
`plugins/StarScript/generated/tablist/<layout-id>.zip` and logs the exact path. It contains
the declared/discovered PNGs, generated font mappings, spacing glyphs, and `pack.mcmeta`.
Layouts without icons write a ZIP only when `exporttablistpack` runs; there it hides the heads of static rows.
Host that ZIP and use [sendresourcepack](Skills-Mechanics-sendresourcepack), or merge its
`assets/` tree into your existing pack and distribute that pack. Re-export after editing PNGs.

MythicCrucible can merge it while generating its own pack. Add the logged path to Crucible's
generation settings, one entry per layout, then generate the pack again:

```yaml
Generation:
  Import:
    FromLocation:
    - plugins/StarScript/generated/tablist/<layout-id>.zip
```

Each client decides whether to show the icons, by whether it loaded this layout's current pack. Players who
declined the pack, or have a different server pack, see plain text instead of boxes. Changing which icons a
layout has makes earlier exports outdated, so its icons stay hidden until the new pack is distributed.
Packs exported by StarScript 1.2.3.3 or older need exporting again.
Changing a placeholder from one predeclared icon to another needs no pack rebuild.
After adding a discovered PNG, reload before exporting. After changing an icon definition,
reopen the layout and distribute the updated pack to viewers.

Pack glyphs draw in the tablist text layer over the native head area, with an opaque backing.
`none`, empty slots, or clients without the glyph pack can still show the client's default
synthetic-player head. Padding uses ordinary spaces and default-font widths, including bold text, so it
needs no pack. Custom fonts, non-ASCII characters, and screen-width clamping can affect alignment. The client still controls
native columns, ping indicators, and the tablist scoreboard objective. This is not an arbitrary
seven-column canvas.

## Example
For a combined Mythic/PAPI example, download [tablist-placeholders.yml](examples/tablist-placeholders.yml)
into `plugins/StarScript/scripts/`. It requires PlaceholderAPI and PacketEvents; all PAPI values
come from StarScript's own expansion, so no additional eCloud expansion is needed. Reload and
run `/placeholdertab` with permission `starscript.example.placeholdertab`. The example includes
a PAPI-selected layout and icon, Mythic player names, relational rows, and legacy colors.
`/placeholdertaboff` restores the previous view; `/placeholdertabpack` exports the glyph pack.

For separate pack files, download [layout.yml](examples/tablist-pack/tablist/layout.yml),
[slots.yml](examples/tablist-pack/tabslot/slots.yml), and
[commands.yml](examples/tablist-pack/Scripts/commands.yml). Copy those directories into one
loaded Mythic pack, reload, and run `/packtab`. Permission: `starscript.example.packtab`.
`/packtaboff` closes it and `/packtabpack` exports its icon pack. The example has three columns
and five configured rows, automatically padded to fourteen rendered rows. This version uses generated
color icons and a default-font glyph, so it needs no extra PNGs. Replace the icons with the
PNG names above when supplying your own artwork. Distribute the exported pack for icon overlays
and precise spacing; text and conditional selection also work before it loads.

Download [server-tablist.yml](examples/server-tablist.yml), copy it to
`plugins/StarScript/scripts/`, reload, and run `/servertab`. The permission is
`starscript.example.servertab`. `/servertaboff` restores the previous view;
`/servertabpack` exports the pack before opening. The example is not bundled with the plugin.

## See Also
- [Override Tablist](Skills-Mechanics-overridetablist)
- [Menus](Skills-Menus)
- [Placeholders](Skills-Placeholders)
- [Send Resource Pack](Skills-Mechanics-sendresourcepack)
