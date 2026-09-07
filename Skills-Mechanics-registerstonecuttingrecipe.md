## Description
Registers a real vanilla stonecutter recipe that shows up in the real stonecutter UI and
StarScript's own `Stonecutter:` GUI regions (which now also fall back to real vanilla
stonecutting recipes, appended after any script-declared matches).


`result` accepts an optional `*N` output count, for example `result=IRON_INGOT*4`.
Without a suffix, the resolved item's original stack size is retained. The registered recipe
result carries this count into recipe previews and crafting.

## Attributes
| Attribute   | Aliases | Description                          | Default |
|-------------|---------|--------------------------------------------|---------|
| id          |         | The recipe's namespaced key                  | none (required) |
| result      |         | The output item token                        | none (required) |
| ingredient  |         | The input item token                         | none (required) |
| group       |         | Groups recipes together in the recipe book    | none    |


## Examples
```yaml
Skills:
- registerstonecuttingrecipe{id=myplugin:cut_diamond;result=DIAMOND;ingredient=DIAMOND_ORE}
```


## Aliases
None.
