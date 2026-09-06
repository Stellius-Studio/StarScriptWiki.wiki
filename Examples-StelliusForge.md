## Description

A standalone forge pack combining StarScript, MythicMobs, MythicCrucible, and MythicEnchants.
Defeat a Cinder Guard for ore and enchanting dust, refine the ore at a campfire, then repair
and enchant a Forge Blade in one six-row menu. All custom item IDs and the enchant definition
are included. No resource pack, Nexo, or ItemsAdder installation is needed for this example.

The pack is optional example content. It is not bundled with StarScript.

| Plugin | Responsibility |
|--------|----------------|
| MythicMobs | Cinder Guard, loot, metaskills, conditions, sounds, and giving items. |
| MythicCrucible | Custom item identity and the blade's right-click item skill. |
| MythicEnchants | Tempered enchant registration, reagent pool, table offers, power calculation, and melee bonus damage. |
| StarScript | Commands, clicked-campfire recipe, metadata/PDC rules, composite GUI, successful-use edits, live recipe conditions, completion callbacks, combined payments, and persistent deliveries. |

## Installation

1. Download [stellius-forge.zip](examples/stellius-forge.zip). Extract its `plugins` folder
   into the server root. It adds `MythicMobs/packs/StelliusForge/` and
   `MythicEnchants/reagents/stellius-forge.yml`; it contains no global plugin configuration.
2. Use StarScript with campfire input/output recipes and GUI item rules, plus MythicMobs,
   MythicCrucible, MythicEnchants, and StarScript's required dependencies. MythicEnchants must
   have `settings.lite-mode: false`, `enchanting.custom-table: true`, and datapack generation
   and installation enabled.
3. Start the server so MythicEnchants generates the new enchant datapack, then stop and start
   it again so Minecraft registers `stelliusforge:tempered`. A script reload alone cannot
   register a new enchantment. On later YAML-only script edits, use `/starscript reload`.
4. Grant `starscript.example.stelliusforge` to players who may open the menu and configure
   refining campfires. Grant `starscript.example.stelliusforge.admin` only to administrators
   who need the repeatable demonstration kit.

Individual source files are also available:

| Download | Server destination |
|----------|--------------------|
| [Items](examples/stellius-forge-pack/Items/forge.yml) | `plugins/MythicMobs/packs/StelliusForge/Items/forge.yml` |
| [Mobs](examples/stellius-forge-pack/Mobs/forge.yml) | `plugins/MythicMobs/packs/StelliusForge/Mobs/forge.yml` |
| [MythicMobs skills](examples/stellius-forge-pack/Skills/forge.yml) | `plugins/MythicMobs/packs/StelliusForge/Skills/forge.yml` |
| [StarScript menu and commands](examples/stellius-forge-pack/Scripts/forge.yml) | `plugins/MythicMobs/packs/StelliusForge/Scripts/forge.yml` |
| [Tempered enchant](examples/stellius-forge-pack/Enchantments/forge.yml) | `plugins/MythicMobs/packs/StelliusForge/Enchantments/forge.yml` |
| [Reagent definition](examples/stellius-forge-reagents.yml) | `plugins/MythicEnchants/reagents/stellius-forge.yml` |

The reagent is installed in MythicEnchants' own folder because the inspected reagent loader
uses a literal `Packs` path, while MythicMobs packs commonly use `packs`. This location also
works on case-sensitive servers.

## Walkthrough

1. In Survival, leave at least six empty inventory slots and run `/stelliusforgekit` as an
   authorized administrator. It gives a blade with five remaining durability, one hammer,
   eight raw ore, and three Tempering Dust. The command is repeatable and grants no XP.
2. Supply XP for the demonstration, for example `/minecraft:experience add @s 40 levels`
   as an operator. Repair the blade before using it in combat.
3. Hold the named Unrefined Forge Ore in your main hand and right-click a lit campfire or
   soul campfire without sneaking. Each inserted ore becomes one Graded Forge Ingot after
   100 cooking ticks, about five seconds at 20 TPS. Pick up the dropped ingots.
4. Run `/stelliusforge`. Put the blade and a graded ingot in the lower input and reagent slots.
   Click the result preview to repair the blade in place. Take it from the input slot afterward.
   Try the hammer in the reagent slot for a reusable alternative.
5. Move the blade to the upper item slot and Tempering Dust to the upper reagent slot.
   Choose an available offer. MythicEnchants applies Tempered; StarScript charges the displayed
   XP cost and one dust, then stamps `stelliusforge:finish=tempered` as string PDC on the blade.
6. Take the blade out and inspect its enchant tooltip. Reopen `/stelliusforge` and click the
   book icon to see completed work, credits, quality ingots, and the first Forge Blade's
   `tempered` PDC finish stamp. Keep the blade in your inventory for this item query.
7. Outside the GUI, right-click with the blade to run its Crucible item skill and MythicMobs
   anvil sound. Hit a mob to use Tempered's additional 1.5 melee damage per enchantment level.

For the loot loop, an administrator can run `/mm mobs spawn SF_CinderGuard 1`. Defeating it
drops 2-4 raw ore and one dust. The kit supplies the initial blade and hammer; this example
does not define a survival crafting recipe for them or automatically spawn mobs.

## Campfire refinement

The StarScript trigger checks the held custom item and the player's permission before
configuring the clicked campfire. `@TargetedLocation` receives that clicked block, so no
world name or coordinates are needed:

```yaml
SF_RefineOre:
  Conditions:
  - haspermission{p=starscript.example.stelliusforge} true
  - wearing{slot=HAND;item=SF_RawOre} true
  Skills:
  - 'campfirecook{input=Crucible:SF_RawOre;output=Crucible:SF_Ingot{pdc.int.stelliusforge:quality=1-5};total=100} @TargetedLocation ~onInteract{action=RIGHT_CLICK_BLOCK;block=CAMPFIRE,SOUL_CAMPFIRE;hand=HAND;ignorecancelled=true}'
```

The output rolls an integer quality from 1 through 5. It keeps the `SF_Ingot` identity and
adds `stelliusforge:quality` as typed PDC. Giving an `SF_Ingot` directly through MythicMobs
does not grade it, so that copy cannot satisfy the repair recipes.

Each campfire holds one persistent custom recipe. Configuring it replaces an earlier custom
recipe on that block. Once configured, other players can insert matching ore without this
setup permission. This is a shared world workstation; the GUI and visit count are per player.

## Repairs and item rules

Recipes are checked in this order. Every successful step costs one XP level:

| Blade state | Reagent | Durability added | Reagent cost |
|-------------|---------|------------------|--------------|
| 0-10 remaining | Quality 4-5 ingot | 450-500 | One ingot. |
| Any damaged blade | Quality 4-5 ingot | 300-400 | One ingot. |
| Any damaged blade | Quality 1-3 ingot | 150-200 | One ingot. |
| Any damaged blade | Forge Hammer with at least 10 durability | 150-200 | Ten hammer durability; hammer kept. |

The first recipe combines metadata and PDC ranges:

```yaml
- Input: 'Crucible:SF_Blade{meta.durability=0-10}'
  Combine: 'Crucible:SF_Ingot{pdc.int.stelliusforge:quality=4-5}'
  Repair: 450-500
  Cost: 1
  ItemCost: 1
```

The reusable reagent uses the nested action syntax:

```yaml
Combine: 'Crucible:SF_Hammer{meta.durability=10-250;consume=false;meta=durability{SUB=10}}'
```

The blade and hammer use their vanilla material durability: 1,561 and 250 respectively.
Repairing keeps the blade's custom identity, enchantments, and other data. A full blade has
no result and pays nothing. Shift-click repeats at most 64 steps, stopping when full or
unable to pay. A hammer below ten remaining durability cannot pay for another step.

## MythicEnchants integration

The reagent definition explicitly matches `SF_Focus` and supplies a pool containing Tempered.
It sets power equations to 5, 15, and 30 inside MythicEnchants, so the demonstration needs no
bookshelf arrangement. MythicEnchants still rolls and validates the actual offers; enchant
levels are determined by its enchanting algorithm, not hard-coded by the menu.

To make location and bookshelves affect this pack, remove the reagent's `table-power` block.
The StarScript group already omits `Power`, allowing MythicEnchants to scan the viewer's
location. Add further enchant IDs to the reagent pool to expand the available outcomes.

The GUI rules are additive:

```yaml
ItemRule: 'Crucible:SF_Blade{use.pdc.string.stelliusforge:finish=tempered}'
ReagentRule: 'Crucible:SF_Focus'
```

StarScript evaluates eligibility against the original items. MythicEnchants applies its
selected offer first; the PDC stamp runs only after successful application. Plain lapis
does not match this menu's reagent rule. Already-enchanted items are not offered another
enchant by this menu.

## Extending the example

Replace `Crucible:` tokens with configured `Nexo:` or `ItemsAdder:` tokens when those plugins
are installed. Change the corresponding MythicEnchants reagent matcher too; a StarScript
recipe matcher does not register an enchanting reagent on another plugin's behalf.

The record book reports visits, completed repairs and enchants, forge credits, and inventory
matches for quality 4-5 ingots. Recipe `OnSuccess` metaskills update the completion counters.
Each completed repair earns five credits. The commission button exchanges two raw ore,
one XP level and five credits for a quality 5 ingot using `itemtransaction`; every cost and
the inventory capacity are checked before anything is charged.

The first completed repair queues two Tempering Dust under the per-player claim ID
`forge-first-repair`, due after 30 seconds. Delivery waits while the player is offline or
their inventory is full. Its receipt survives restarts and prevents another first-repair
reward. The first enchant also schedules the named `SF_TemperingTip` metaskill after
60 seconds. An overdue job waits for that player to return.

Both regions use their existing `Conditions` field to check forge access while the menu
is open and again before completion. Removing the player's permission blocks new work.
MythicEnchants continues to own offer generation and application.

## See Also

- [Recipe Conditions and Callbacks](Skills-Menus-RecipeCallbacks)
- [Inventory Queries](Skills-Mechanics-queryitems)
- [Combined Payments](Skills-Mechanics-itemtransaction)
- [Deliveries and Jobs](Skills-Mechanics-queuedelivery)
- [Item Rules](Skills-Menus-ItemRules)
- [Artisan Workshop](Skills-Menus-ArtisanWorkshop)
- [Campfire Cook](Skills-Mechanics-campfirecook)
- [Pack Scripts](Skills-PackScripts)
