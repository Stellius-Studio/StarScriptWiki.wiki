## Introduction
A functional archetype section is a sibling of [`Menu:`](Skills-Menus)/`Skills:` that turns some
of a menu's slots from decoration into a real working furnace / anvil / crafting table / station /
stonecutter / grindstone / brewing stand / loom / cartography table / smithing table / enchanting
table. `Menu:` stays purely visual (`Display:`/`Schema:`/`Icons:`); every field below controls
actual game behavior instead.

A script can declare **more than one** functional section at once (a Furnace section AND an
Anvil section in the same menu, for example): they all get assembled into one composite GUI by
whichever `open<Archetype>` mechanic (or [`openstarmenu`](Skills-Mechanics-openstarmenu)) opens
it. Every slot a section claims (via its `Icons:` `Mapping:` references) must already exist
somewhere in `Menu: Schema:`. Every `open<Archetype>` mechanic is interchangeable:
`openfurnace`, `openanvil`, `openworkbench`, `openstonecutter`, `opengrindstone`, `openbrewing`,
`openloom`, `opencartography`, `opensmithing`, `openenchanting`, and the generic `openstarmenu`
all resolve a script by name and assemble whichever sections it declares; the distinct names
just document intent. `Station:` has no `open*` alias of its own; open it with `openstarmenu`.

### `vanilla=true`: the real native window

Every named `open<Archetype>` mechanic also takes **`vanilla=true`** (aliases `native`, `real`,
`digital`). That skips the script system entirely and opens the **genuine native
`InventoryType`** for that station: a real anvil / enchanting table / loom / smithing table /
stonecutter / grindstone / cartography table / crafting table, with all its native client and
server behavior, as a "digital" one that needs no placed block. `name=` is not required.

```yaml
- openanvil{vanilla=true} @self          # the real anvil UI, real rename/repair/enchant-merge
- openenchanting{vanilla=true} @self     # the real table, MythicEnchants' table hook applies to it
- openworkbench{vanilla=true} @self      # the real 3×3 + recipe book
```

`openstarmenu` and `openstorage` have no single native type, so `vanilla=true` is a config error
there.

#### Digital furnace & brewing stand

`openfurnace{vanilla=true}` / `openbrewing{vanilla=true}` also open the **real native**
furnace / brewing-stand window (with the flame and bubble progress arrows), and, unlike a
plain block-less native inventory, they are **fully functional and persistent**. The plugin
ticks the smelt / brew simulation itself while the window is open and drives the native
progress arrows; on close, disconnect, or server stop it saves that player's contents **and**
in-progress fuel / cook / brew state, reloading them the next time they open one. Progress only
advances while the window is open (a closed one is paused, the honest behavior for a block-less
station).

Smelting uses every real server furnace recipe (vanilla + datapack + plugin); fuel uses the
vanilla burn-time table; brewing uses every registered potion mix. Optional tuning:

| Field | Meaning | Default |
|-------|---------|---------|
| `fuel` | Comma list of `MATERIAL:ticks`: add new fuels or re-time existing ones (`fuel=NETHERITE_INGOT:12000,MY_LOG:400`). `:0` makes a material not burn. Checked before the vanilla table. | (vanilla table) |
| `cookspeed` | Smelt-time multiplier (`2.0` = twice as fast). | `1.0` |
| `brewtime` | Brew duration in ticks. | `400` |
| `brewsperfuel` | Brews one blaze powder is worth. | `20` |

```yaml
- 'openfurnace{vanilla=true;fuel=BLAZE_ROD:4800;cookspeed=1.5} @self'
- 'openbrewing{vanilla=true;brewtime=200} @self'
```

Most archetypes (all but Workbench) share one shape: a top-level section holding a `Groups:`
list, where each group is one self-contained station with its own slots AND its own nested
`Recipes:` list. Multiple groups in one section means multiple independent stations in the same
menu (e.g. two separate furnaces).

**Vanilla-recipe fallback, at a glance:** Workbench, Furnace (per-recipe, via `Vanilla: true`),
Stonecutter, Brewing, Anvil (group-level, via `Vanilla: true`; see its own section below for
why this one works differently under the hood), Smithing (`Vanilla: true`), and Enchanting (its
default) all fall back to real server-computed results for anything your own `Recipes:` don't
match. Each section still gives you a genuinely working archetype even with zero custom recipes
declared. Grindstone, Loom, and Cartography are the exceptions with **no** vanilla fallback:
their real math isn't exposed as queryable data anywhere, so they're entirely
script/recipe-driven.


## Output quantities

Recipe `Output` tokens accept a `*N` suffix to set the number of items produced per craft,
for example `Output: minecraft:iron_ingot*4`. This applies to Workbench, Furnace, Anvil,
Grindstone, Stonecutter, Loom, Cartography, Smithing, Brewing, and Station recipes, including
each Station `Output` and `OverCookOutput` list entry. It also works with custom item providers
and item rules, such as `MythicItem:reward*3` or `input{meta.display-name=Refined}*2`.

The suffix sets the output count; it does not multiply ingredient costs. Without a suffix,
the item provider's stack size is retained (one for a plain material or `input`). Result-slot
previews and recipe preview callbacks use the same count as the output that will be produced.

Station recipes split large outputs across their output slots. Furnace and Brewing recipes
require the entire result to fit in their single output or bottle slot; otherwise they retain
the input instead of discarding extra items. Brewing applies the output count to each item in
a matching bottle slot, previews that total, and consumes the shared reagent once when at
least one slot completes. For example, two input items and `Output: IRON_INGOT*4` produce
eight ingots, provided all eight fit in that bottle slot.
Station overcook replacements also wait until all replacement items fit.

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
| `Storage` | Persistence key, required for the region to actually open (a warning is logged and the region skipped without one). | (required) |
| `Personal` | `true` scopes progress/contents to each individual player instead of one shared station everyone sees. | `false` |
| `Groups` | One or more stations, each with `Input:`/`Fuel:`/`Output:` (`Icons:` `Mapping:` references) and its own `Recipes:` list. | (none) |

**Recipe fields:** `Input` (item to match, required), `Vanilla` (`true` = look up the real
vanilla smelting result instead of a custom `Output:`), `Output` (custom result item, ignored
when `Vanilla: true`), `Time` (ticks to complete, default `200`), `Experience` (XP awarded,
default `0`), `Conditions` (live skill conditions checked when selecting a recipe and again before completion).
Visible offers refresh every second. A failed condition can become true without reopening the menu.
See [Recipe Conditions and Callbacks](Skills-Menus-RecipeCallbacks).

Recipes without player conditions keep progressing after every viewer closes the menu (persisted per
`Storage:` key), same as a real vanilla furnace continues smelting unattended.


## `Anvil:`
Recipes support [item metadata/PDC rules and reusable reagents](Skills-Menus-ItemRules).
Use `Repair: 150-200` instead of `Output` to add remaining durability in place, capped at
the item's maximum. The result slot is the repair button; the item stays in the input slot.
Full items pay no further costs. See [anvil repair amounts](Skills-Menus-ItemRules#anvil-repair-amounts).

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
| `Groups` | One or more stations, each with `Input:`/`Combine:`/`Result:` (`Mapping:` references; `Combine:` is optional, for a single-item recipe) and its own `Recipes:` list. | (none) |

**Recipe fields:** `Input` (required), `Combine` (second ingredient, optional), `Output` (result
item), `Cost` (levels charged), `ItemCost` (how many of the combine item consumed), `MaxCost`
(a level cap above which the recipe is blocked, vanilla-anvil style), `Conditions` (evaluated
once at GUI open, same as Furnace).

`Time` delays anvil operations. Costs are charged only when the completed operation is taken,
and input changes reset the wait. Normal output recipes deliver to the player's inventory;
repair recipes update the input item in place. Anvil previews retain their rolled metadata
values while the input stacks remain unchanged.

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

**Group fields (in addition to the ones above):** `Vanilla` (`true`; unlike Furnace's per-recipe
flag, this is a **group-level** setting: when no `Recipes:` entry matches the current
`Input:`/`Combine:`, fall back to a REAL vanilla anvil computation instead of leaving the result
empty), `Name` (optional rename text applied by that vanilla fallback, since there's no in-GUI text
field in this chest-style system the way a real anvil has, so a name is supplied directly as
config instead).

The vanilla fallback gives you genuine repair (same-item or matching-material), enchantment
merging (with vanilla's real compatibility/max-level rules), renaming, and vanilla's real
prior-work cost formula, computed by actually constructing a real (never shown to any player)
vanilla anvil calculation bound to the requesting player, reading back its result, and discarding
it. **If [MythicEnchants](https://github.com/stelliusstudio/mythicenchants) is installed, its own
anvil logic applies automatically**, with no separate configuration needed, since MythicEnchants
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
| `Recipes` | Top-level list (not nested under `Groups:`, since Workbench has only one station per section). Each entry's `Grid:` is a 9-item shaped pattern to match against the grid's actual contents. | (none) |

An input that matches no custom `Recipes:` entry automatically falls back to a REAL vanilla
`Bukkit.getCraftingRecipe(...)` lookup, tried for every grid state: a Workbench section gives you
a normal crafting table for free, with custom recipes layered on top, not a blank slate that needs
every recipe defined by hand. (Furnace/Stonecutter/Brewing/Anvil also fall back to real
server-computed results, each in its own archetype-appropriate way; see their own sections below.
Grindstone is the one archetype with no vanilla fallback at all, since a real grindstone's
repair/disenchant math isn't exposed as queryable data anywhere.)

Taking the result runs a real craft: the result is given to the player, and each contributing grid
cell is decremented by one. Shift-clicking the result crafts repeatedly until an ingredient runs
out or the player's inventory is full.


## `Station:`
A domain-neutral **timed multi-ingredient** crafting station, for cooking, alchemy, smithing,
assembly, or rituals. Unlike `Workbench:` (a fixed 3×3 shaped grid) a Station matches an
**order-independent set** of ingredients, each optionally with a count, and keeps working in the
background after the menu closes (persisted per `Storage:` key, exactly like `Furnace:`).

```yaml
Station:
  Storage: my-station     # required: the persistence key
  Personal: true          # per-player (default false = one shared station)
  Groups:
  - Ingredients: [S1, S2, S3, S4]   # the unordered input slots (Mapping: tokens)
    Craft: C                        # the button slot
    Output: O                       # one Mapping: token, or a list of them
    # Fuel: F                       # optional; only engages if a recipe declares Fuel:
    Recipes:
    - Ingredients:
      - Item: MythicItem:onion            # bare token form: just an Item
      - Item: minecraft:water_bucket
        Return: minecraft:bucket          # hand the empty bucket back after the craft
      - Item: minecraft:chicken
      Output: MythicItem:broth
      Time: 200
    - Ingredients:
      - minecraft:carrot*3               # *N = a required count
      - MythicItem:vegetable_stock
      - Item: MythicItem:wild_thyme
        Skills:                           # runs on completion (see "The skill hook")
        - 'setnbt{slot=var:station-output;custom=true;key=meal-skills;value=Thyme} @self'
      Output: [MythicItem:soup, minecraft:bowl]   # multi-output
      Time: 300
      OverCookTime: 600                   # ticks the finished result may sit before it burns
      OverCookOutput: MythicItem:burnt_soup
      Skills:                             # recipe-level completion hook
      - 'message{m="You made a soup."} @self'
```

| Section field | Description | Default |
|-------|-------------|---------|
| `Storage` | Persistence key, required for the region to open (a warning is logged and it's skipped without one). | (required) |
| `Personal` | `true` scopes progress/contents to each player instead of one shared station. | `false` |
| `Groups` | One or more stations, each with `Ingredients:`/`Craft:`/`Output:` (+ optional `Fuel:`) `Mapping:` references and its own `Recipes:` list. | (none) |

**Recipe fields:**

| Field | Description |
|-------|-------------|
| `Ingredients` | A **list**. Each entry is either a bare token string (`- minecraft:carrot*3`) or a map `{ Item: <token*N>, Skills: [...], Return: <keep\|token> }`. Matching is a multiset: the ingredient slots must collectively hold ≥ `count` items satisfying each entry's `Item:` token. |
| `Output` | A single result token or a list of tokens, each optionally `*N`. |
| `Time` | Ticks to cook (default `200`). Progress persists and continues in the background. |
| `Fuel` | Optional item token consumed over the cook (only used when the group declares a `Fuel:` slot). |
| `Skills` | Recipe-level skill lines run once on completion; see below. |
| `OverCookTime` | Ticks the finished result may sit uncollected in the output slot before it overcooks (`0` = never). |
| `OverCookOutput` | Token or list the result becomes when it overcooks. Empty ⇒ no overcook even with `OverCookTime > 0`. |
| `Conditions` | Live skill conditions checked for recipe selection and again before completion, same as `Furnace:`. |

**Per-component `Return:`** (vanilla's bucket/bottle handoff, made explicit and per-recipe):

- omitted → the component is consumed (`count` removed).
- `Return: keep` → **not** consumed: matched and required, but left in place (a tool/catalyst).
- `Return: <token>` → any resolver token; `count` consumed, `count` of the resolved item returned
  (into the emptied ingredient slot → the crafter's inventory → dropped at their feet). An
  explicit `*N` on the return token fixes the returned amount instead.

**Every item field** (`Item:` / `Return:` / `Output:` / `Fuel:`) takes the full resolver
vocabulary: bare/namespaced vanilla, `MythicItem:`, `Crucible:`, `Nexo:`, `ItemsAdder:`.

**Opening:** like every other archetype, `openstarmenu{name=<script>}` opens a `Station:` menu;
there is no separate `open*` mechanic for it.

### The skill hook

On completion the Station runs the recipe's `Skills:` lines, then each matched component's
`Skills:` lines, as **one skill chain** (one execution, so a `<skill.var.x>` set by one line is
visible to the next), with:

- the crafting player as caster,
- the **freshly-crafted output item** bound to the skill variable `station-output`; address it
  with `slot=var:station-output` on `setnbt`/`getnbt`/any item mechanic. A mechanic that mutates
  it writes the very stack the Station then places in the output slot.
- string vars `craft-recipe` (the first output token) and `craft-station` (the script name).

The region itself stamps nothing and knows nothing about skills: the lines do the work. A common
pattern: the recipe `Skills:` seeds an NBT tag, each component appends its own id to it, and a
separate `~onItemConsume` script reads that tag back (`getnbt`) and dispatches
(`forEachValue` → `variableskill{s=<skill.value>}`), so a crafted item's effect is composed from
what went into it. Closing the menu does not skip the hook: the player who started the cook
remains its caster. If that player is offline, a cook that needs player skills or conditions
waits at completion with its ingredients intact. The player identity and progress persist
across restarts, so completion can run when the player returns and the station is loaded.

### Overcook

If a recipe sets `OverCookTime` (> 0) and `OverCookOutput`, the finished result is watched in the
output slot after completion. If it's still sitting there `OverCookTime` ticks later, it swaps to
the resolved `OverCookOutput`. Taking the result (any change to the output slots) cancels the
pending overcook.

### Water buckets

`Item: minecraft:water_bucket` on its own is consumed whole, with no empty bucket back. Add
`Return: minecraft:bucket` to hand it back.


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
    - Input: STONE
      Output: STONE_SLAB*2
```
A plain chest-style GUI, **not** a real `InventoryType.STONECUTTER`. No fuel/cost/combine, since a
real stonecutter has neither.

| Field | Description | Default |
|-------|-------------|---------|
| `Groups` | One or more stations, each with `Input:` (one slot) and `Results:` (1-12 `Mapping:` references, the paginated result-list slots) and its own `Recipes:` list. | (none) |
| `PrevPage` / `NextPage` | Optional `Mapping:` references for page-flip buttons, when more matching recipes exist than fit in `Results:` at once. | (none) |

Every `Recipes:` entry whose `Input:` matches the current input item is shown, one per result
slot, mirroring real vanilla's client-side multi-recipe list for a single input, paged via
`PrevPage:`/`NextPage:` when there are more matches than result slots.

Script-declared `Recipes:` matches are shown first, followed by every real server-registered
`StonecuttingRecipe` (vanilla defaults or plugin-added, e.g. via
[`registerstonecuttingrecipe`](Skills-Mechanics-registerstonecuttingrecipe)) whose input choice
also accepts the current item: a Stonecutter section gives you every real vanilla stonecutting
option for free, with custom recipes appearing first in the list.
When a matching script recipe already produces the same plain vanilla item and quantity,
the equivalent server recipe is omitted from the result grid to avoid duplicate choices.

The bundled `scripts/functional-guis.yml` example explicitly lists all 254 vanilla Java 1.21.11
stonecutting recipes across 58 input materials, including every copper oxidation and waxed
variant. The list uses the quantities from that version's game data. Existing server copies
of the example are preserved on plugin updates; copy the updated `CustomStonecutter` section
into your script to use the complete explicit list.

Each successful result click consumes one input and awards the displayed output count.
Server-registered recipes retain their per-craft quantity, such as two slabs from one stone.
For script-declared recipes, append `*N` to `Output` to set the count explicitly, for example
`Output: minecraft:stone_slab*2`. Without a suffix, the resolved item's original stack size is
used (one for a plain vanilla material). If the player's inventory cannot fit the entire
output, the craft awards nothing and consumes no input.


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
(a real grindstone has no queryable recipe list to fall back on): fully script/recipe-driven,
same as Furnace's custom path.

| Field | Description | Default |
|-------|-------------|---------|
| `Groups` | One or more stations, each with `Input:`/`Lower:`/`Result:` (`Lower:` optional, mirrors Anvil's `Combine:`) and its own `Recipes:` list. | (none) |

**Recipe fields:** same shape as `Anvil:` (`Input`, `Combine` maps here conceptually to `Lower`,
`Output`, `Conditions`); no `Cost`/`ItemCost`/`MaxCost`, a grindstone has no level-cost concept.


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
| `Storage` | Persistence key, required for the region to open, same as Furnace. | (required) |
| `Personal` | Same as Furnace's: scope to one player instead of a shared station. | `false` |
| `Groups` | One or more stations, each with `Ingredient:`/`Fuel:`/`Bottles:` (`Bottles:` is 1-3 `Mapping:` references, mirroring a real brewing stand's 3-bottle rack) and its own `Recipes:` list. | (none) |

One shared ingredient/fuel/timer per group; each bottle slot is transformed **in place**, so there's
no separate `Result:` slot the way Furnace/Anvil/Grindstone have one, since a real brewing stand
transforms the bottles that are already there. Keeps progressing in the background after the menu
closes, same as Furnace.

Script-declared `Recipes:` are checked first; a bottle/ingredient combination that matches none of
them falls back to the running server's native brewing recipes and registered custom mixes,
including [`registerbrewingrecipe`](Skills-Mechanics-registerbrewingrecipe). Paper reads its
native brewing engine; Spigot checks StarScript's registered mixes before native recipes.
There is no need to repeat a registered mix in this region's `Recipes:` list just to use it.

On Minecraft 26.3 the fallback reads the brewing recipe manager, but virtual brewing retains
a 400-tick base rather than physical-stand fuel-speed and start-event behavior. Virtual menus
do not evaluate the new world-dependent brewing-fuel providers. Physical Spigot custom stands
also have insertion and progress-bar limits; see [Paper and Spigot: brewing](Paper-and-Spigot#brewing).


## `Loom:` / `Cartography:` / `Smithing:`

Three variants of one "up-to-three ingredient slots → one result slot, recompute on every
change" archetype, the same recompute discipline as `Stonecutter:`/`Grindstone:`. All plain
chest-style GUIs, **not** the matching real `InventoryType`.

```yaml
Smithing:
  Groups:
  - Base: T        # smithing template slot (or: Loom = banner, Cartography = filled map)
    Middle: B      # base item slot         (Loom = dye,       Cartography = paper/pane)
    Addition: A    # material slot          (Loom = pattern item; Cartography unused)
    Result: R
    Vanilla: true
    Recipes:
    - Input: DIAMOND_SWORD       # matched against the Base slot
      Combine: DIAMOND_BLOCK     # matched against the Middle slot (optional)
      Addition: NETHERITE_INGOT  # matched against the Addition slot (optional)
      Output: NETHERITE_SWORD
```

| Field | Description | Default |
|-------|-------------|---------|
| `Groups` | One or more stations. | (none) |
| `Base` | Required: the first ingredient slot's `Mapping:` reference. | (required) |
| `Middle` | Optional second ingredient slot. | (none) |
| `Addition` | Optional third ingredient slot (only Smithing normally uses all three). | (none) |
| `Result` | Required: the result slot's `Mapping:` reference. | (required) |
| `Vanilla` | Fall back to real server recipes when no script recipe matches. **Smithing only**, see below. | `false` |
| `Recipes` | Each recipe: `Input:` (= Base), `Combine:` (= Middle), `Addition:` (= third), `Output:`, `Conditions:`. Every item field takes the full [`RecipeItemResolver`](Skills-Menus-Archetypes) token grammar (vanilla / `MythicItem:` / `Crucible:` / `Nexo:` / `ItemsAdder:`). | (none) |

Taking the result hands the item to the player and decrements each contributing ingredient by
one; shift-click crafts repeatedly until an ingredient runs out.

**`Vanilla: true` fallback:** only **Smithing** has one; it consults every real
`SmithingRecipe` (vanilla trims / netherite upgrades, plus anything registered via
[`registersmithingrecipe`](Skills-Mechanics-registersmithingrecipe)). Loom and Cartography have
no Bukkit recipe registry at all (their results are computed entirely server-internal with no
API), so a `Vanilla: true` Loom/Cartography group with no matching script recipe simply yields
nothing: declare the results you want as `Recipes:`.

**Opening:** `openloom` / `opencartography` / `opensmithing` (or the generic `openstarmenu`).


## `Enchanting:`

A working enchanting table: an item slot, an optional reagent slot, and up to three offer
buttons. A plain chest-style GUI, **not** a real `InventoryType.ENCHANTING`.

```yaml
Enchanting:
  Groups:
  - Item: I
    Reagent: L          # optional: lapis, or a MythicEnchants reagent item
    Offers: [O1, O2, O3] # 1-3 offer-button Mapping: references, top to bottom
    Power: -1            # -1 = scan bookshelves around the viewer; a number = fixed power
    Charge: true         # deduct the XP cost + consume one reagent on a successful enchant
```

| Field | Description | Default |
|-------|-------------|---------|
| `Groups` | One or more stations. | (none) |
| `Item` | Required: the item-to-enchant slot's `Mapping:` reference. | (required) |
| `Reagent` | Optional reagent/lapis slot. The server's "assume lapis" config still applies when omitted. | (none) |
| `Offers` | 1-3 `Mapping:` references for the offer buttons. | (required) |
| `Power` | Fixed table power, or `-1` to scan around the viewer (MythicEnchants shelf-scan when its table is enabled, else the vanilla 15-bookshelf cap). | `-1` |
| `Charge` | `false` makes every offer free (no XP, no reagent consumed). Creative-mode players are never charged. | `true` |

**MythicEnchants:** when [MythicEnchants](Skills-Menus-Archetypes) is installed and its custom
enchanting table is enabled, offers are computed and applied through its API, the exact same
algorithm the real table uses, so custom enchants, reagent pools, and per-table power all work.
Without it (or with its custom table disabled), a real vanilla enchant computation backs the
offers.

Clicking an offer applies it to the item, then (unless `Charge: false`) deducts the XP level
cost and consumes one reagent. Offers repreview whenever the item or reagent changes.

**Opening:** `openenchanting` (aliases `openenchant`, `openenchantingtable`), or `openstarmenu`.


## See Also
- [Menus](Skills-Menus): the `Menu:`/`Icons:` visual schema every archetype above sits on top of.
- [Augments & Storage](Skills-Menus-Augments): dynamic archetype-swapping slots, and persisted free storage.
- [`openstarmenu`](Skills-Mechanics-openstarmenu) / `openfurnace` / `openanvil` / `openworkbench` / `openstorage` / `openstonecutter` / `opengrindstone` / `openbrewing`: all open the same assembled menu; see [`openstarmenu`](Skills-Mechanics-openstarmenu)'s page for why they're interchangeable.
