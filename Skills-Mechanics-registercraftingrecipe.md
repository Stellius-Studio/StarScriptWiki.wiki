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
| group | g | Groups recipes together in the recipe book | none |
| returnItem | return, ri | An additional item token, Mythic drop type or drop table awarded per successful craft | none |
| exact | | Resolves nonempty ingredients as exact item choices, including item metadata | false |
| managed | | Restores a replaced recipe when this registration is unloaded | false |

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
and `event-recipe-namespace` identify the selected native recipe. Automated crafters emit
`~onCrafterCraft` and need their own progression policy.
