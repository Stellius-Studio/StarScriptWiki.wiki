## Description
Registers a real vanilla smithing-table transform recipe (template + base + addition → result,
same shape as netherite upgrades).

## Paper and Spigot

On Spigot, `copynbt=false` replaces the prepared result with the configured result item, without
merging the base item's data. Paper follows its native smithing recipe behavior; the recorded
Paper 1.21.11 check retained base enchantments even with `copynbt=false`. Check the resulting
item on your Paper version if stripping base data is essential.
See [Paper and Spigot](Paper-and-Spigot#smithing-menus-and-villager-trades).


`result` accepts an optional `*N` output count, for example `result=IRON_INGOT*4`.
Without a suffix, the resolved item's original stack size is retained. The registered recipe
result carries this count into recipe previews and crafting.

## Attributes
| Attribute  | Aliases | Description                                                          | Default |
|------------|---------|---------------------------------------------------------------------------|---------|
| id         |         | The recipe's namespaced key                                                | none (required) |
| result     |         | The output item token                                                      | none (required) |
| template   |         | The template-slot item token                                               | none (required) |
| base       |         | The base-slot item token                                                   | none (required) |
| addition   |         | The addition-slot item token; omit for an empty-choice addition slot        | empty choice |
| copynbt    |         | Whether to copy the base item's data onto the result                       | true    |


## Examples
```yaml
Skills:
- registersmithingrecipe{id=myplugin:fire_sword;result=MythicItem:fire_sword;template=PAPER;base=DIAMOND_SWORD;addition=BLAZE_POWDER}
```


## Aliases
None.
