## Description

`~onWorldEditSelectionClear` observes a WorldEdit/FAWE selection changing from
having selected points to having none. Alias: `~onFaweSelectionClear`.
Available in Free and Premium with WorldEdit or FastAsyncWorldEdit enabled.
PacketEvents is not required.

Clearing an already empty selection does not repeat this event. Provider
failures, unloaded selection worlds and players leaving do not imply a clear.
Current bounds are reset; the `selection-previous-` variables preserve the prior
complete area's bounds when one existed.

This uses the same debounced observer and context as
[onWorldEditSelection](Skills-Triggers-worldeditSelection). It cannot cancel
the original operation. A clear followed by a new selection within one polling
interval may be observed as the final selection change only.

## Filters and variables

`world`/`w` and `type`/`shape` match the previous selected world and selector
type. The optional `change` filter matches `CLEAR`. Variables are documented on
the generic trigger page; `selection-change` is `CLEAR` and
`selection-selected` is `false`.

## Examples

```yaml
SelectionCleared:
  Skills:
  - message{m="Cleared your selection in <skill.var.selection-previous-world>."} @self ~onWorldEditSelectionClear
```

See [clearworldeditselection](Skills-Mechanics-clearworldeditselection) for
clearing a selection from a skill.
