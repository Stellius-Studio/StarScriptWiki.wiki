## Description
Removes one Bukkit recipe by id, or clears the Bukkit recipe registry. Removing the
original ID of a [mirrored crafting recipe](Skills-Mechanics-registercraftingrecipe#mirrored-shapes)
also removes its generated mirrors.

## Paper and Spigot

On Spigot, this also removes StarScript's registered custom brewing mixes. `id=` removes one
mix, `all=true` removes all of them, and `all=true;vanillaonly=true` removes only mixes whose
keys use the `minecraft:` namespace. It does not remove native brewing rules merely because
they also produce a potion.

On Paper, native `PotionMix` entries are separate from Bukkit's recipe registry and are not
removed by this mechanic, including with `all=true`. Re-registering a custom brewing mix with
the same ID replaces it. See [Paper and Spigot](Paper-and-Spigot#brewing).


## Attributes
| Attribute    | Aliases | Description                                                                     | Default |
|--------------|---------|-------------------------------------------------------------------------------------|---------|
| id           |         | The recipe's namespaced key to remove; required unless `all=true`                    | none    |
| all          |         | `true` clears Bukkit recipes and, on Spigot, StarScript custom brewing mixes; see the exclusions above | false   |
| vanillaonly  |         | With `all=true`, only strips `minecraft:`-namespaced recipes, re-adding everything else | false   |


## Examples
```yaml
Skills:
- removerecipe{id=minecraft:acacia_boat}
```

```yaml
Skills:
- removerecipe{all=true;vanillaonly=true}
```


## Aliases
None.
