## Introduction
A separate [Tablist](Skills-Tablists) section uses schema tokens for the player's tab overlay,
with live player sections and resource-pack icon mappings.

A `Menu:` section turns a script into a GUI, MythicMobs/MythicRPG custom-menu styled
(`Display:`/`Schema:`/`Icons:`), opened for a player with [`openstarmenu`](Skills-Mechanics-openstarmenu).

Menus and utility station windows are available on Paper and Spigot. Brewing and smithing have
platform-specific behavior; see [Paper and Spigot](Paper-and-Spigot#smithing-menus-and-villager-trades)
before relying on identical recipe results or physical-stand timing.

`Menu:` itself is **purely visual**: it never decides what's functionally IN the GUI. What makes
a menu into a working furnace, anvil, crafting table, or persisted storage chest is entirely
which *sibling sections* the same script also declares; see [Functional
Archetypes](Skills-Menus-Archetypes) and [Augments & Storage](Skills-Menus-Augments). A script can
combine several at once (a Furnace section AND an Anvil section AND free Storage slots, all in
one GUI): every `open<Archetype>` mechanic (`openfurnace`, `openanvil`, `openworkbench`,
`openstorage`, `openstonecutter`, `opengrindstone`, `openbrewing`) opens the exact same assembled
menu; they're kept as separate mechanic names purely so a skill line reads with clear intent,
not because they do different things. If you don't need that readability, [`openstarmenu`](Skills-Mechanics-openstarmenu)
alone is enough for any menu, however many sections it combines, and it's the only way to open a
menu whose functional section is [`Station:`](Skills-Menus-Archetypes#station) (a timed
multi-ingredient crafting station), which has no `open*` alias of its own.


## The `Menu:` section
```yaml
WarpMenu:
  Skills:
  - openstarmenu{name=WarpMenu} @self
  Menu:
    Display: "<gold>Warp Menu"
    Schema:
    - 'X X X X X X X X X'
    - 'X . SP . SU . NT . X'
    - 'X X X X X X X X X'
    Icons:
      Border: {Mapping: X, Material: GRAY_STAINED_GLASS_PANE, Display: " "}
      Spawn: {Mapping: SP, Material: BEACON, Display: "<aqua>Spawn"}
      Summit: {Mapping: SU, Material: SNOW_BLOCK, Display: "<white>Summit"}
      Nether: {Mapping: NT, Material: NETHERRACK, Display: "<red>Nether Hub"}
```

| Field | Description | Default |
|-------|-------------|---------|
| `Display` | The inventory's title (MiniMessage supported). | `"Menu"` |
| `Schema` | Rows of whitespace-separated tokens, one token per slot, left to right, top to bottom. Every row must tokenize to the same length. `.` is a conventional "empty slot" placeholder: any token with no matching `Icons:` `Mapping:` is simply left empty. | (none) |
| `Size` | Inventory size in slots. | `max(9, schema rows × row length)` |
| `Type` | A `MenuType` name (`FURNACE`/`ANVIL`/`WORKBENCH`/`STORAGE`/`STONECUTTER`/`GRINDSTONE`/`BREWING`/`GENERIC`), or a plain Bukkit `InventoryType` name (e.g. `HOPPER`). **Not consulted for what the menu actually contains**, purely cosmetic/legacy; see below. | `GENERIC` |
| `Storage` / `Personal` | The older, still-supported way to declare a free-storage region without a dedicated [`Storage:`](Skills-Menus-Augments#storage) section; `Storage:` (the sibling section) takes priority when both are present. | (none) / `false` |

### About `Type:`
`Type:` exists so a script's intent reads naturally (`Type: FURNACE` for a furnace-flavored menu)
but **does nothing at runtime** except for the plain `GENERIC` value, which is the escape hatch
for a purely decorative menu that wants a specific Bukkit `InventoryType` (e.g. `HOPPER`) instead
of the default chest-style grid. Every other value, including `SMOKER`/`BLAST_FURNACE`, which
have no dedicated section of their own (they're just a [`Furnace:`](Skills-Menus-Archetypes#furnace)
section with a smaller per-recipe `Time:`), is accepted purely for readability. What a menu
actually contains always comes from which sibling sections (`Furnace:`, `Anvil:`, `Workbench:`,
...) the script declares, never from `Type:`.


## Values from the opening skill

In the current development build, both editions can show values computed before
`openstarmenu` (or another `open<Archetype>` mechanic) runs. A title, icon display name or
lore line containing `<skill.var.NAME>` is resolved once using that opening cast and the
recipient player. Each viewer receives a separate presentation snapshot; the shared
script/menu definition is unchanged.

```yaml
WalletMenu:
  Commands:
  - name: walletmenu
  Skills:
  - getstorage{key=coins;var=coins;default=0}
  - openstarmenu{name=WalletMenu} @self
  Menu:
    Display: '<gold>Wallet: <skill.var.coins>'
    Size: 9
    Schema: ['W . . . . . . . .']
    Icons:
      Wallet:
        Mapping: W
        Material: EMERALD
        Display: '<green>Your wallet'
        Lore: ['<gray>Coins: <skill.var.coins>']
```

Reopening computes a new snapshot. These cast values are not a live balance subscription;
an already-open menu can show its opening values until it is reopened. All animation-frame
text containing cast variables is snapshotted too. Text without cast variables retains the
existing viewer/animation placeholder path.

This affects presentation only. Item materials/models, layouts, click skill lines and
click conditions are not substituted from the opening cast. Actions still evaluate their
own current permissions, prices and state when clicked. No opening `SkillMetadata` is
retained by the menu. Native Java callers using the existing two-argument
`MenuOpener.open(player, script)` keep the previous context-free behavior; the new
three-argument overload accepts an opening cast.

For constructor-time prices, command definitions and menu structures from a separate
`config.yml`, see [Script Configuration](Script-Configuration).

## `Icons:`
Each `Icons:` entry is one button/decoration, keyed by a descriptive name (used in
[`~onMenuIconClick`](Skills-Triggers-menuIconClick)'s `icon=` filter and error messages) and
placed via its own `Mapping:` token, which must appear somewhere in `Schema:`. Two `Icons:`
entries can never share a `Mapping:`: that's a load error, not a silent overwrite.

| Field | Description | Default |
|-------|-------------|---------|
| `Mapping` | The `Schema:` token this icon occupies. Required, must be unique across the menu. | (none, required) |
| `Material` | The icon's item material. Mutually exclusive with `Frames:`. | `AIR` |
| `Display` | The icon's display name (MiniMessage supported). Mutually exclusive with `Frames:`. | (none) |
| `Lore` | The icon's lore lines. Mutually exclusive with `Frames:`. | (none) |
| `Frames` | A list of animation frames (each its own `Material`/`Display`/`Lore`/model map); see [Animation](#animation) below. Mutually exclusive with `Material`/`Display`/`Lore`. | (none) |
| `Interval` | Ticks between frame advances. Required (and must be positive) when `Frames:` is set. | (none) |
| `CustomModelId` | Legacy single-int custom model data, for resource packs keyed off the old system. Sugar for a single `CustomModelFloats` entry: the old int form IS a single float in the modern component (confirmed against real Paper 1.21.11 source). | (none) |
| `CustomModelFloats` / `CustomModelFlags` / `CustomModelStrings` / `CustomModelColors` | The modern (1.21.4+) list-based custom model data component, the same fields [`custommodeldatacomponent`](Skills-Mechanics-custommodeldatacomponent) sets on a live item, applied directly to this icon instead. `CustomModelColors` is a list of hex `RRGGBB` strings. | (none) |
| `Model` | Overrides the icon's client-side model key (e.g. `mynamespace:custom_sword`), the same, independent mechanism [`setitemmodel`](Skills-Mechanics-setitemmodel) sets on a live item. | (none) |
| `Skills` | Skill lines run on ANY click of this icon, as a fallback. | (none) |
| `Click` | Per-`ClickType` line lists (`LEFT`, `RIGHT`, `SHIFT_LEFT`, `MIDDLE`, `DROP`, ... any of Bukkit's 14 `ClickType` values) that **replace** `Skills:` for that one click type, rather than running in addition to it. | (none) |
| `Conditions` / `ClickConditions` | Skill condition lines (same syntax as a script's own `Conditions:`) gating whether `Skills:`/`Click:` runs at all for this icon; both keys are equivalent and merge into one combined check list. | (none) |

An icon is free to have `Skills:`/`Click:` lines with no `Conditions:` at all (always runs), or
`Conditions:` with no lines (a pure decoration that still emits `~onMenuIconClick`). Every icon,
whether it sits on a purely decorative slot or on top of a functional archetype's input/output
slot, can act as a clickable button this way; nothing about being "just decoration" limits what
an icon can do.

```yaml
Icons:
  CustomIcon:
    Mapping: C
    Material: PAPER
    Display: "<gold>Custom-Textured Icon"
    CustomModelId: 1001
```
A resource pack keyed off the modern `Model:` system instead of custom model data can use that
field directly:
```yaml
Icons:
  ModelIcon:
    Mapping: M
    Material: PAPER
    Model: mynamespace:custom_icon
```

Inside an icon's own `Skills:`/`Click:` lines, three extra skill variables are always available:
`<skill.var.click-type>` (the `ClickType` name), `<skill.var.click-slot>` (the raw slot number
clicked), and `<skill.var.click-icon>` (this icon's own name).


## Animation
```yaml
Icons:
  Beacon:
    Mapping: B
    Interval: 10
    Frames:
    - {Material: BEACON, Display: "<aqua>Pulsing..."}
    - {Material: SEA_LANTERN, Display: "<aqua>Pulsing..."}
```
An icon with `Frames:` (instead of a single static `Material:`/`Display:`/`Lore:`) cycles through
every listed frame, advancing one frame every `Interval:` ticks, looping indefinitely. Each frame
is its own independent set of fields; nothing carries over between frames that don't repeat a
field.

Every field a static icon can have, `Material`/`Display`/`Lore` AND `CustomModelId`/
`CustomModelFloats`/`CustomModelFlags`/`CustomModelStrings`/`CustomModelColors`/`Model`, is also
available per-frame, so an animation can cycle through different resource-pack models/textures,
not just different vanilla materials:
```yaml
Icons:
  AnimatedCustomIcon:
    Mapping: A
    Interval: 5
    Frames:
    - {Material: PAPER, Display: "<gold>Spinning...", CustomModelId: 1001}
    - {Material: PAPER, Display: "<gold>Spinning...", CustomModelId: 1002}
    - {Material: PAPER, Display: "<gold>Spinning...", CustomModelId: 1003}
```


## Click routing: `Skills:`/`Click:` vs `~onMenuIconClick`
Every icon click fires BOTH mechanisms, independently:

1. **The icon's own `Skills:`/`Click:` lines** (gated by its own `Conditions:`): this is the
   icon acting as its own self-contained button, nothing to do with the trigger system at all.
2. **[`~onMenuIconClick`](Skills-Triggers-menuIconClick)**: fires unconditionally on every click
   of every icon in every menu (functional or decorative), exposing `event-conditions-passed` so a
   *different* script can react even when the icon's own `Conditions:` denied its own lines. Use
   this to layer extra behavior onto an icon without editing the menu script itself, or to
   centralize logging/analytics across every menu on the server.

Neither one replaces the other, and using one doesn't require using both: a purely decorative
icon with no `Skills:`/`Conditions:` of its own still fires `~onMenuIconClick` for anything
listening for it.


## Functional slots don't stop being icons
A slot claimed by a functional archetype (a furnace's input slot, a workbench's crafting grid
square, ...) can still have its own `Icons:` entry with `Skills:`/`Conditions:`/`Click:`,
useful for feedback (a sound/particle on successful insert) layered on top of the archetype's own
real item-handling behavior, which always takes priority for the slot's actual contents.


## See Also
- [Item Rules & Repairs](Skills-Menus-ItemRules): exact/ranged metadata and PDC checks, reusable ingredients, and anvil repair ranges.
- [Functional Archetypes](Skills-Menus-Archetypes): Furnace/Anvil/Workbench/Station/Stonecutter/Grindstone/Brewing sections.
- [Augments & Storage](Skills-Menus-Augments): dynamic archetype-swapping slots, and persisted free storage.
- [`openstarmenu`](Skills-Mechanics-openstarmenu): opens a script's `Menu:` to a player.
- [`~onMenuIconClick`](Skills-Triggers-menuIconClick): the independent click trigger, with its own filter config.
- [`openplayerinventory`](Skills-Mechanics-openplayerinventory) / [`openenderchest`](Skills-Mechanics-openenderchest): a REAL player's own inventory/ender chest, not a `Menu:` at all.

## Recipe conditions and callbacks

Functional recipes share live `Conditions`, `OnPreview`, `OnSuccess` and `OnFailure`.
See [Recipe Conditions and Callbacks](Skills-Menus-RecipeCallbacks) for configuration
and item snapshot variables.

## Item counts and StatBonus

Set `StackAmount:` from 1 through 99 on a menu icon or on each entry under `Frames:`. When omitted, the chosen material or item supplies its own amount.

See [StatBonus regions](Skills-Menus-StatBonus) for persistent item slots, vanilla equipment mirrors, player inventory buttons, and owner inspection. See [openstarmenu](Skills-Mechanics-openstarmenu#per-opening-contents-and-owner-views) for filling a decorative layout from a skill value.
