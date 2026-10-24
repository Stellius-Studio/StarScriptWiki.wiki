## Description

`hideselection` removes a named packet selection mapping, cancels its pending
scan and stops its optimized movement updates. Aliases: `clearselectionpreview`, `hideselectionpreview`. Requires
PacketEvents and is available in Free and Premium.

It also removes native fake anchors or packet display edges created by
`showselection{style=structure}`. Standalone bounds use
[hidestructurebounds](Skills-Mechanics-hidestructurebounds) with the separate
`bounds` group/ID defaults.

| Option | Aliases | Default | Meaning |
| --- | --- | --- | --- |
| `id` | | `worldedit` | Exact mapping ID. |
| `group` | | `selections` | Exact mapping group. |
| `viewer` | `player` | `caster` | Player whose mapping is removed; a player entity target overrides it. |

Options accept placeholders. Removal uses normal fake-entity packet budgets
and can take multiple ticks for a large group. It does not alter the player's
WorldEdit selection or the real world. Use
[clearworldeditselection](Skills-Mechanics-clearworldeditselection) to clear
selection points. The generic `removefakeentities` also removes named mappings
and supports group/all cleanup.

```yaml
HideMyMapping:
  Skills:
  - hideselection @self

HideWhenSelectionClears:
  Skills:
  - hideselection{id=editing;group=selections} ~onWorldEditSelectionClear
```

See [showselection](Skills-Mechanics-showselection).
