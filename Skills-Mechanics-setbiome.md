## Description

`setbiome` is an alias of [changebiome](Skills-Mechanics-changebiome). It changes the real
world biome and supports StarScript profiles registered at server startup, without datapacks
or PacketEvents.

For a profile named `enchanted` with `base: minecraft:plains`:

```yaml
EnchantTheWorld:
  Skills:
  - setbiome{biome=enchanted:plains;radius=32} @selfLocation
```

Use a location targeter. `radius` is measured in blocks; optional `duration` is measured in
ticks. See [changebiome](Skills-Mechanics-changebiome) for configuration, persistence,
rollback and all attributes. Use [setplayerbiome](Skills-Mechanics-setplayerbiome) to change
only one player's view.
