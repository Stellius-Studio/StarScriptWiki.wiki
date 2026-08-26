## Description
True if the target location's block belongs to the given vanilla block tag. Distinct from
`isitemtagged`, which only checks the caster's main-hand item against the item tag registry.


## Attributes
| Attribute | Aliases | Description                                              | Default |
|-----------|---------|-----------------------------------------------------------------|---------|
| tag       |         | The block tag's key name, without the `minecraft:` prefix (e.g. `trapdoors`) | none (required) |


## Examples
```yaml
Skills:
- message{m="<aqua>That's a trapdoor."} @self ~onInteract ?isblocktagged{tag=trapdoors}
```


## Aliases
None.
