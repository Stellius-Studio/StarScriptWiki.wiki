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
```yaml
Skills:
- registercraftingrecipe{id=myplugin:fancy_stick;result=STICK;shaped=true;ingredients=IRON_INGOT,AIR,AIR,IRON_INGOT}
```

```yaml
Skills:
- registercraftingrecipe{id=myplugin:strong_emerald;result=MythicItem:strong_emerald;shaped=false;ingredients=EMERALD,EMERALD,EMERALD}
```


## Aliases
None.

## Exact items and managed recipes

`id`, `result` and `ingredients` now resolve placeholders at cast time. `result=var:name` accepts a cast-local item snapshot. `exact=true` resolves every nonempty ingredient to an ExactChoice, including deterministic metadata/PDC item-rule tokens or `var:` snapshots; stack counts do not increase per-slot consumption. The default remains the existing material/provider choice behavior.

`managed=true` opts the recipe into script lifecycle cleanup. Script unload/reload removes managed registrations and restores recipes they replaced; the next load must register current definitions again. Use `~onReload{source=StarScript;sync=true}`, which fires after initial script loading and every subsequent script rebind. Registrations remain per-recipe. Invalid definitions do not replace an existing recipe during the same registration call.

Natural crafting must enforce progression on `~onCraft`, not only through recipe-book discovery. `event-recipe`, `event-recipe-key` and `event-recipe-namespace` identify the selected native recipe. Automated crafters emit `~onCrafterCraft` and need a separate policy.
