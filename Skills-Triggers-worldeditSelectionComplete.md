## Description

`~onWorldEditSelectionComplete` observes a changed WorldEdit/FAWE selection
that is now fully defined. Alias: `~onFaweSelectionComplete`. Available in
Free and Premium with WorldEdit or FastAsyncWorldEdit enabled. PacketEvents is
not required.

It fires when the first complete area is observed and when an already complete
area changes. Unchanged selections do not repeat. An existing selection when
monitoring starts or a player joins is a silent baseline.

This uses StarScript's debounced synchronous observer, with the same polling,
filter and context contracts as
[onWorldEditSelection](Skills-Triggers-worldeditSelection). It cannot cancel
the original selection operation. No chunks are loaded and no real blocks are
changed.

## Examples

```yaml
SelectionReady:
  Skills:
  - message{m="Selected <skill.var.selection-volume> bounding positions."} @self ~onWorldEditSelectionComplete{type=cuboid}
```

`world`/`w`, `type`/`shape`, and `change` filters are supported. Current and
`selection-previous-` skill variables are listed on the generic selection
trigger page. This trigger's current state is always complete.
