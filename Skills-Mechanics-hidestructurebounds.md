## Description

`hidestructurebounds` removes a named packet bounds display, restoring the world
display beneath native anchors or removing its display-edge entities. Aliases: `clearstructurebounds`,
`hidebounds`, `clearbounds`. Requires PacketEvents; available in Free and
Premium without WorldEdit or FAWE.

| Option | Aliases | Default | Meaning |
| --- | --- | --- | --- |
| `id` | | `bounds` | Exact owner ID. |
| `group` | | `bounds` | Exact owner group. |
| `viewer` | `player` | `caster` | Player whose display is removed; a player entity target such as `@self` overrides this. |

Options accept placeholders. The mechanic removes either renderer without
changing real blocks. For a display created by
`showselection{style=structure}`, use
[hideselection](Skills-Mechanics-hideselection), whose default owner is
`group=selections;id=worldedit`.

```yaml
HideBuildBounds:
  Skills:
  - hidestructurebounds{id=build} @self
```

See [showstructurebounds](Skills-Mechanics-showstructurebounds).
