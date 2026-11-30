## Description

Registers a vanilla shaped or shapeless crafting recipe for crafting tables, player crafting
grids and the recipe book. StarScript's functional `Workbench:` menus also use these recipes.

Item fields accept bare or namespaced vanilla materials such as `IRON_INGOT` and
`minecraft:iron_ingot`, or provider item IDs such as `MythicItem:some_id`, `Crucible:some_id`,
`Nexo:some_id` and `ItemsAdder:some_id`. `water_bottle` and `minecraft:water_bottle` match a
water potion, including when used as recipe ingredients.

`result` accepts an optional `*N` output count, for example `result=IRON_INGOT*4`.
Without a suffix, the resolved item's original stack size is retained. The registered recipe
result carries this count into recipe previews and crafting.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| id | | The recipe's namespaced key | required |
| result | r | The output item token, with an optional `*N` count | required |
| shaped | shape, s | `true` for shaped crafting or `false` for shapeless crafting | true |
| ingredients | in | Shaped recipes use 4 or 9 comma-separated entries in row order, with blank or `AIR` entries for empty slots. Shapeless recipes accept 1 to 9 ingredients | required |
| horizontal | h | Registers a left-right mirror of a shaped recipe | false |
| vertical | v | Registers a top-bottom mirror of a shaped recipe | false |
| group | g | Groups recipes together in the recipe book | none |
| returnItem | return, ri | An additional item token, Mythic drop type or drop table awarded per successful craft | none |
| exact | | Resolves nonempty ingredients as exact item choices, including item metadata | false |
| managed | | Restores a replaced recipe when this registration is unloaded | false |

## Mirrored shapes

Use `horizontal=true` to swap the left and right columns and `vertical=true` to swap the
top and bottom rows. Enabling both adds the horizontal, vertical and combined layouts,
skipping identical layouts. These flags apply to shaped recipes only. Vanilla shaped
crafting already matches horizontally mirrored inputs.

```yaml
- craftrecipe{id=example:mirrored_axe;r=GOLDEN_AXE;in=GOLD_INGOT,GOLD_INGOT,AIR,GOLD_INGOT,STICK,AIR,AIR,STICK,AIR;h=true;v=true}
```

Discover `example:mirrored_axe` to show the original layout in the recipe book. The extra
layouts can be assembled by hand under the default crafting rules. They share the original
result, exact ingredient choices and `returnItem`. StarScript reports the original recipe ID
for these layouts in `~onCraft` and `~onCrafterCraft`.

Minecraft's limited-crafting gamerule requires the specific native recipe ID to be
discovered. Layouts that need a hidden mirror recipe, such as the upside-down axe, require
limited crafting to be disabled for the player to craft them.

Re-registering the original replaces its mirrors. Removing the original with
[removerecipe](Skills-Mechanics-removerecipe) also removes its mirrors, and `managed=true`
includes them in unload and reload cleanup.

## Returned items

`returnItem` awards the configured item or drop once per completed recipe execution.
Shift-clicking several crafts awards the return for each completed craft. A recipe whose
`result` produces several items still awards one return per recipe execution. Item returns can
include a count such as `returnItem=GLASS_BOTTLE*3`.

Cancelled crafts award no return. Vanilla ingredient remainders, such as the three empty
buckets from a cake recipe, are also retained. Item returns enter the player's inventory and
any overflow drops at the player's location. An [automated crafter](Skills-Triggers-crafterCraft)
drops the return above the crafter block after a successful craft.

## Examples

The mechanic runs when its skill executes, so recipe registrations need a trigger.
`~onReload{source=StarScript;sync=true}` runs after the initial script load and after every
`/ss reload`.

```yaml
register_recipes:
  Hidden: true
  Trigger: ~onReload{source=StarScript;sync=true}
  Skills:
  - registercraftingrecipe{id=myplugin:fancy_stick;result=STICK;shaped=true;ingredients=IRON_INGOT,AIR,AIR,IRON_INGOT}
  - craftrecipe{id=myplugin:strong_emerald;r=MythicItem:strong_emerald;shape=false;in=EMERALD,EMERALD,EMERALD}
  - recipe{id=stellius_coal-block_dye;g=black_dyes;shape=false;in=coal,water_bottle;r=black_dye;ri=glass_bottle}
```

The shapeless dye recipe consumes one coal and one water bottle. It produces black dye and
returns one glass bottle per completed craft.

`~onServerStart` also works and runs on server startup. A recipe script added later can use
the reload trigger to apply its registration through `/ss reload`.

A recipe that cannot be registered logs a warning with its ID, the reason and its skill line.
For example, `Could not register crafting recipe 'sstest:bad_item': ingredient #1 'oak_slabb' is not a known item`.
`/recipe give <player> <id>` checks whether the server knows the recipe. A `consolelog` line
before registration can confirm that the registration skill ran.

## Recipe command completion

On Paper, the original IDs of registered StarScript recipes appear in Minecraft's
`/recipe give <player> <namespace>:` and `/recipe take` tab completion after the
registration skill runs. Generated mirrors stay hidden. `updateserverrecipes` refreshes
client recipe data separately.

## Aliases

`craftrecipe`, `recipe`

## Exact items and managed recipes

`id`, `result`, `ingredients` and `returnItem` resolve placeholders at cast time.
`result=var:name` accepts a cast-local item snapshot. `exact=true` resolves every nonempty
ingredient to an ExactChoice, including deterministic metadata/PDC item-rule tokens and
`var:` snapshots. Stack counts do not increase per-slot consumption. The default uses the
existing material/provider choice behavior.

`managed=true` opts the recipe into script lifecycle cleanup. Script unload/reload removes
managed registrations and restores recipes they replaced. The next load registers the current
definitions again. Use `~onReload{source=StarScript;sync=true}`, which runs after initial
loading and each script rebind. Registrations remain per recipe. Invalid definitions preserve
an existing recipe during the same registration call.

Natural crafting can enforce progression on `~onCraft`. `event-recipe`, `event-recipe-key`
and `event-recipe-namespace` identify the recipe, using the original ID for generated mirrors. Automated crafters emit
`~onCrafterCraft` and need their own progression policy.
