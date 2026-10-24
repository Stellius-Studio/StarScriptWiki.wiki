## Description

Clears a player's WorldEdit/FAWE selection while retaining its selector type.
Available in Free and Premium with WorldEdit or FastAsyncWorldEdit enabled.
PacketEvents is not required. No real blocks are changed.

Aliases: `weclear`, `faweclear`, `clearweselection`.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `player` | `owner` | Online owner: caster/self, trigger, UUID or exact name. Supports placeholders. An entity target directly selects that player. | `caster` |
| `var` | `variable` | Result variable prefix. | `selection` |

Clearing an already empty selection succeeds. The mechanic clears the
selection in its own world and sends WorldEdit's CUI update. It does not change
clipboard contents or undo history. Shared result variables are documented on
[getworldeditselection](Skills-Mechanics-getworldeditselection).

## Examples

```yaml
ClearMySelection:
  Skills:
  - clearworldeditselection{var=selection} @self
```

A previously selected area produces
[onWorldEditSelectionClear](Skills-Triggers-worldeditSelectionClear) when the
observer next samples it. Existing packet selection displays retain their
normal duration unless a script hides or replaces them.
