## Introduction
A functional archetype section is a sibling of [`Menu:`](Skills-Menus)/`Skills:` that turns some
of a menu's slots from decoration into a real working furnace/anvil/crafting table/stonecutter/
grindstone/brewing stand. `Menu:` stays purely visual (`Display:`/`Schema:`/`Icons:`); every field
below controls actual game behavior instead.

A script can declare **more than one** functional section at once (a Furnace section AND an
Anvil section in the same menu, for example) — they all get assembled into one composite GUI by
whichever `open<Archetype>` mechanic (or [`openstarmenu`](Skills-Mechanics-openstarmenu)) opens
it. Every slot a section claims (via its `Icons:` `Mapping:` references) must already exist
somewhere in `Menu: Schema:`.

Five of the six archetypes (all but Workbench) share one shape: a top-level section holding a
`Groups:` list, where each group is one self-contained station with its own input/output/fuel
slots AND its own nested `Recipes:` list. Multiple groups in one section means multiple
independent stations in the same menu (e.g. two separate furnaces).

**Vanilla-recipe fallback, at a glance:** Workbench, Furnace (per-recipe, via `Vanilla: true`),
Stonecutter, Brewing, and Anvil (group-level, via `Vanilla: true` — see its own section below for
why this one works differently under the hood) all fall back to real server-computed results for
anything your own `Recipes:` don't match — each section still gives you a genuinely working
archetype even with zero custom recipes declared. Grindstone is the one archetype with **no**
vanilla fallback at all — a real grindstone's repair/disenchant math isn't exposed as queryable
data anywhere, so it's entirely script/recipe-driven.


## `Furnace:`
```yaml
Skills:
- openfurnace{name=CustomSmelter} @self
Menu:
  Display: "<gold>Custom Smelter"
  Schema:
  - 'I . F . O'
  Icons:
    InSlot: {Mapping: I, Material: IRON_ORE}
    FuelSlot: {Mapping: F, Material: COAL}
    OutSlot: {Mapping: O, Material: IRON_INGOT}
Furnace:
  Storage: custom-smelter
  Groups:
  - Input: I
    Fuel: F
    Output: O
    Recipes:
    - Input: IRON_ORE
      Vanilla: true
      Time: 200
    - Input: RAW_COPPER
      Output: COPPER_INGOT
      Time: 100
      Experience: 0.5
```

| Field | Description | Default |
|-------|-------------|---------|
| `Storage` | Persistence key — required for the region to actually open (a warning is logged and the region skipped without one). | (required) |
| `Personal` | `true` scopes progress/contents to each individual player instead of one shared station everyone sees. | `false` |
| `Groups` | One or more stations, each with `Input:`/`Fuel:`/`Output:` (`Icons:` `Mapping:` references) and its own `Recipes:` list. | (none) |

**Recipe fields:** `Input` (item to match, required), `Vanilla` (`true` = look up the real
vanilla smelting result instead of a custom `Output:`), `Output` (custom result item, ignored
when `Vanilla: true`), `Time` (ticks to complete, default `200`), `Experience` (XP awarded,
default `0`), `Conditions` (skill condition lines, evaluated once when the GUI opens — not
re-checked live per placement, so a recipe that fails its conditions is simply excluded from that
session's available recipes rather than blocked per-attempt).

Keeps progressing in the background even after every viewer closes the menu (persisted per
`Storage:` key) — same as a real vanilla furnace continues smelting unattended.


## `Anvil:`
```yaml
Anvil:
  Groups:
  - Input: I
    Combine: C
    Result: R
    Recipes:
    - Input: WOODEN_SWORD
      Combine: DIAMOND
      Output: DIAMOND_SWORD
      Cost: 3
```
A plain chest-style GUI, **not** a real `InventoryType.ANVIL`, so
cost/output are fully script-driven for a matched `Recipes:` entry.

| Field | Description | Default |
|-------|-------------|---------|
| `Groups` | One or more stations, each with `Input:`/`Combine:`/`Result:` (`Mapping:` references — `Combine:` is optional, for a single-item recipe) and its own `Recipes:` list. | (none) |

**Recipe fields:** `Input` (required), `Combine` (second ingredient, optional), `Output` (result
item), `Cost` (levels charged), `ItemCost` (how many of the combine item consumed), `MaxCost`
(a level cap above which the recipe is blocked, vanilla-anvil style), `Conditions` (evaluated
once at GUI open, same as Furnace).

### Real vanilla (and MythicEnchants) fallback
```yaml
Anvil:
  Groups:
  - Input: I
    Combine: C
    Result: R
    Vanilla: true
    Name: "<gold>Reforged"
    Recipes:
    - Input: MYTHIC_SWORD
      Combine: MYTHIC_UPGRADE_CORE
      Output: MYTHIC_SWORD_PLUS
      Cost: 10
```

**Group fields (in addition to the ones above):** `Vanilla` (`true` — unlike Furnace's per-recipe
flag, this is a **group-level** setting: when no `Recipes:` entry matches the current
`Input:`/`Combine:`, fall back to a REAL vanilla anvil computation instead of leaving the result
empty), `Name` (optional rename text applied by that vanilla fallback — there's no in-GUI text
field in this chest-style system the way a real anvil has, so a name is supplied directly as
config instead).

The vanilla fallback gives you genuine repair (same-item or matching-material), enchantment
merging (with vanilla's real compatibility/max-level rules), renaming, and vanilla's real
prior-work cost formula — computed by actually constructing a real (never shown to any player)
vanilla anvil calculation bound to the requesting player, reading back its result, and discarding
it. **If [MythicEnchants](https://github.com/stelliusstudio/mythicenchants) is installed, its own
anvil logic applies automatically** — no separate configuration needed — since MythicEnchants
hooks the exact same underlying computation a real vanilla anvil uses, and this fallback drives
that same real computation rather than reimplementing it.

Script-declared `Recipes:` are always checked first; the vanilla fallback only ever applies when
none of them match, same priority order Furnace/Stonecutter/Brewing's own vanilla fallbacks use.


## `Workbench:`
```yaml
Workbench:
  Grid:
  - AIR, AIR, AIR
  - AIR, STICK, AIR
  - AIR, AIR, AIR
  Result: R
  Recipes:
  - Grid: [DIAMOND, DIAMOND, DIAMOND, AIR, STICK, AIR, AIR, STICK, AIR]
    Output: DIAMOND_PICKAXE
```
A plain chest-style GUI, **not** a real `InventoryType.WORKBENCH`.

| Field | Description | Default |
|-------|-------------|---------|
| `Grid` | Exactly 9 `Icons:` `Mapping:` references, row-major, for the 3×3 crafting grid slots. | (required, exactly 9) |
| `Result` | The result slot's `Mapping:` reference. | (required) |
| `Recipes` | Top-level list (not nested under `Groups:` — Workbench has only one station per section). Each entry's `Grid:` is a 9-item shaped pattern to match against the grid's actual contents. | (none) |

An input that matches no custom `Recipes:` entry automatically falls back to a REAL vanilla
`Bukkit.getCraftingRecipe(...)` lookup, tried for every grid state — a Workbench section gives you
a normal crafting table for free, with custom recipes layered on top, not a blank slate that needs
every recipe defined by hand. (Furnace/Stonecutter/Brewing/Anvil also fall back to real
server-computed results, each in its own archetype-appropriate way — see their own sections below.
Grindstone is the one archetype with no vanilla fallback at all, since a real grindstone's
repair/disenchant math isn't exposed as queryable data anywhere.)


## `Stonecutter:`
```yaml
Stonecutter:
  Groups:
  - Input: I
    Results: [R1, R2, R3, R4]
    PrevPage: PP
    NextPage: NP
    Recipes:
    - Input: STONE
      Output: STONE_BRICKS
    - Input: STONE
      Output: STONE_STAIRS
```
A plain chest-style GUI, **not** a real `InventoryType.STONECUTTER`. No fuel/cost/combine — a
real stonecutter has neither.

| Field | Description | Default |
|-------|-------------|---------|
| `Groups` | One or more stations, each with `Input:` (one slot) and `Results:` (1-12 `Mapping:` references, the paginated result-list slots) and its own `Recipes:` list. | (none) |
| `PrevPage` / `NextPage` | Optional `Mapping:` references for page-flip buttons, when more matching recipes exist than fit in `Results:` at once. | (none) |

Every `Recipes:` entry whose `Input:` matches the current input item is shown, one per result
slot — mirroring real vanilla's client-side multi-recipe list for a single input, paged via
`PrevPage:`/`NextPage:` when there are more matches than result slots.

Script-declared `Recipes:` matches are shown first, followed by every real server-registered
`StonecuttingRecipe` (vanilla defaults or plugin-added, e.g. via
[`registerstonecuttingrecipe`](Skills-Mechanics-registerstonecuttingrecipe)) whose input choice
also accepts the current item — a Stonecutter section gives you every real vanilla stonecutting
option for free, with custom recipes appearing first in the list.


## `Grindstone:`
```yaml
Grindstone:
  Groups:
  - Input: I
    Lower: L
    Result: R
    Recipes:
    - Input: DIAMOND_SWORD
      Output: DIAMOND_SWORD
```
A plain chest-style GUI, **not** a real `InventoryType.GRINDSTONE`. No vanilla-recipe fallback
(a real grindstone has no queryable recipe list to fall back on) — fully script/recipe-driven,
same as Furnace's custom path.

| Field | Description | Default |
|-------|-------------|---------|
| `Groups` | One or more stations, each with `Input:`/`Lower:`/`Result:` (`Lower:` optional, mirrors Anvil's `Combine:`) and its own `Recipes:` list. | (none) |

**Recipe fields:** same shape as `Anvil:` (`Input`, `Combine` maps here conceptually to `Lower`,
`Output`, `Conditions`) — no `Cost`/`ItemCost`/`MaxCost`, a grindstone has no level-cost concept.


## `Brewing:`
```yaml
Brewing:
  Storage: custom-brewer
  Groups:
  - Ingredient: ING
    Fuel: F
    Bottles: [B1, B2, B3]
    Recipes:
    - Input: WATER_BOTTLE
      Output: POTION
      Time: 400
```
A plain chest-style GUI, **not** a real `InventoryType.BREWING`.

| Field | Description | Default |
|-------|-------------|---------|
| `Storage` | Persistence key — required for the region to open, same as Furnace. | (required) |
| `Personal` | Same as Furnace's — scope to one player instead of a shared station. | `false` |
| `Groups` | One or more stations, each with `Ingredient:`/`Fuel:`/`Bottles:` (`Bottles:` is 1-3 `Mapping:` references, mirroring a real brewing stand's 3-bottle rack) and its own `Recipes:` list. | (none) |

One shared ingredient/fuel/timer per group; each bottle slot is transformed **in place** — there's
no separate `Result:` slot the way Furnace/Anvil/Grindstone have one, since a real brewing stand
transforms the bottles that are already there. Keeps progressing in the background after the menu
closes, same as Furnace.

Script-declared `Recipes:` are checked first; a bottle/ingredient combination that matches none of
them falls back to every real server-registered potion mix (vanilla defaults, or anything added
via `Bukkit.getPotionBrewer().addPotionMix(...)`, including this plugin's own
[`registerbrewingrecipe`](Skills-Mechanics-registerbrewingrecipe)) — a Brewing section gives you a
real, working brewing stand for free, with custom recipes layered on top. (Bukkit's public
`PotionBrewer` API has no read path for registered mixes, so this fallback is implemented via a
verified reflective lookup into Paper server internals rather than a plain public-API call — worth
knowing if you're auditing what StarScript touches outside documented APIs.)


## See Also
- [Menus](Skills-Menus) — the `Menu:`/`Icons:` visual schema every archetype above sits on top of.
- [Augments & Storage](Skills-Menus-Augments) — dynamic archetype-swapping slots, and persisted free storage.
- [`openstarmenu`](Skills-Mechanics-openstarmenu) / `openfurnace` / `openanvil` / `openworkbench` / `openstorage` / `openstonecutter` / `opengrindstone` / `openbrewing` — all open the same assembled menu; see [`openstarmenu`](Skills-Mechanics-openstarmenu)'s page for why they're interchangeable.
