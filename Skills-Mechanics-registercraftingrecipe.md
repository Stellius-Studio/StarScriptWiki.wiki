## Description
Registers a real vanilla shaped or shapeless crafting recipe, and it shows up in the actual
crafting table/recipe book, not just StarScript's own `Workbench:` GUI regions (which already
fall back to real vanilla recipes automatically). Item fields accept the same token vocabulary
as the GUI-recipe system: a bare/namespaced vanilla material (`IRON_INGOT`,
`minecraft:iron_ingot`), or a prefixed custom item id (`MythicItem:some_id`, `Crucible:some_id`,
`Nexo:some_id`, `ItemsAdder:some_id`).


`result` accepts an optional `*N` output count, for example `result=IRON_INGOT*4`.
Without a suffix, the resolved item's original stack size is retained. The registered recipe
result carries this count into recipe previews and crafting.

## Attributes
| Attribute    | Aliases | Description                                                                      | Default |
|--------------|---------|-------------------------------------------------------------------------------------|---------|
| id           |         | The recipe's namespaced key                                                           | none (required) |
| result       |         | The output item token                                                                 | none (required) |
| shaped       |         | `true` for a shaped recipe, `false` for shapeless                                     | true    |
| ingredients  |         | CSV of 4 (2x2) or 9 (3x3) item tokens, row-major; blank/`AIR` = empty slot             | none (required) |
| group        |         | Groups recipes together in the recipe book                                            | none    |


## Examples

The mechanic only runs when its skill runs, so it needs a trigger. A script with no `Trigger:`
(or no `~on...` token) never executes and registers nothing. Recipes registered once stay
registered until the server stops, so run the mechanic on a load trigger:

```yaml
register_recipes:
  Trigger: ~onReload{source=StarScript;sync=true}
  Skills:
  - registercraftingrecipe{id=myplugin:fancy_stick;result=STICK;shaped=true;ingredients=IRON_INGOT,AIR,AIR,IRON_INGOT}
  - registercraftingrecipe{id=myplugin:strong_emerald;result=MythicItem:strong_emerald;shaped=false;ingredients=EMERALD,EMERALD,EMERALD}
```

`~onReload{source=StarScript;sync=true}` fires after the initial script load and again after
every `/ss reload`, so new or edited recipes apply without a restart. `~onServerStart` also
works, but it only fires on the real server start: a recipe script added and then loaded with
`/ss reload` does nothing until the next restart.

A recipe that cannot be registered logs a console warning naming the recipe, the reason and
the line, for example:
`Could not register crafting recipe 'sstest:bad_item': ingredient #1 'oak_slabb' is not a known item`.
If a recipe is missing and nothing is logged, the skill never ran: check its trigger, for example
with a `consolelog` line before it. `/recipe give <player> <id>` shows whether the server knows
the recipe.


## Aliases
None.

## Exact items and managed recipes

`id`, `result` and `ingredients` now resolve placeholders at cast time. `result=var:name` accepts a cast-local item snapshot. `exact=true` resolves every nonempty ingredient to an ExactChoice, including deterministic metadata/PDC item-rule tokens or `var:` snapshots; stack counts do not increase per-slot consumption. The default remains the existing material/provider choice behavior.

`managed=true` opts the recipe into script lifecycle cleanup. Script unload/reload removes managed registrations and restores recipes they replaced; the next load must register current definitions again. Use `~onReload{source=StarScript;sync=true}`, which fires after initial script loading and every subsequent script rebind. Registrations remain per-recipe. Invalid definitions do not replace an existing recipe during the same registration call.

Natural crafting must enforce progression on `~onCraft`, not only through recipe-book discovery. `event-recipe`, `event-recipe-key` and `event-recipe-namespace` identify the selected native recipe. Automated crafters emit `~onCrafterCraft` and need a separate policy.
