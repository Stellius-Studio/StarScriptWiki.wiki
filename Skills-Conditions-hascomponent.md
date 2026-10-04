## Description
True if the caster's main-hand item has the given data component set. A generic escape hatch
for any data component not covered by a dedicated condition.

Works on Paper and Spigot. Paper queries its component API; Spigot queries the running server's
native component registry. The component must exist on that Minecraft version. Switching
platforms does not add components from a newer release.
See [Paper and Spigot](Paper-and-Spigot#items-conditions-and-saved-player-data).


## Attributes
| Attribute | Aliases | Description                                                              | Default |
|-----------|---------|----------------------------------------------------------------------------------|---------|
| component |         | Namespaced data-component registry key to check for (e.g. `minecraft:food`)      | none (required) |


## Examples
```yaml
Skills:
- message{m="that item is edible"} @trigger ?hascomponent{component="minecraft:food"}
```


## Aliases
None.
