## Description

Checks whether an online player has a complete WorldEdit/FAWE selection.
Available in Free and Premium with WorldEdit or FastAsyncWorldEdit enabled;
PacketEvents is not required. Provider errors, offline players and asynchronous
checks return false.

Aliases: `hasweselection`, `hasfaweselection`.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `player` | `owner` | Selection owner: caster/self, trigger, UUID or exact name. Supports placeholders. | `caster` |
| `complete` | | `true` requires a fully defined selection; `false` accepts any selected point. | `true` |

## Examples

```yaml
Skills:
- message{m="Your selection is ready."} @self ?hasworldeditselection
- message{m="You have started selecting."} @self ?hasworldeditselection{complete=false}
```

This check has no block-count limit. See
[getworldeditselection](Skills-Mechanics-getworldeditselection) for reading
bounds and [worldeditselectioncontains](Skills-Conditions-worldeditselectioncontains)
for shape-accurate containment.
