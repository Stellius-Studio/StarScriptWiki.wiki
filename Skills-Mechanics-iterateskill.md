## Description

Runs a skill sequentially for a fixed count, list, or map. Use `op=next` at the end of the body so a delayed step finishes before the next item begins. `op=stop` ends the named loop. Both control operations need the same `id` as the start. Put work that follows the loop in `then=`.

| Attribute | Description | Default |
| --- | --- | --- |
| op / operation | `start`, `next`, or `stop`. | `start` |
| id | Loop identifier, 1–180 letters, digits, underscores, periods, or hyphens. | Required |
| count / values | Iteration count, or a typed list or map. `count` accepts an integer or an `=`-prefixed Mythic expression. Use one option. | Required for start |
| from | Starting index for `count` mode. | `1` |
| skill / s | Loop body. | Required for start |
| then | Continuation after the loop finishes or stops. | Empty |
| valuevar, keyvar, indexvar | Result names for each entry in the body. | `loop-value`, `loop-key`, `loop-index` |
| listkey | Expose the one-based list position as the key. | `true` |
| keyorder | `insertion` or `natural` for map keys. Natural order puts numeric keys such as `2` before `10`. | `insertion` |
| limiterror | Expose `iteration_error` and record a trace error if the loop runs through every supplied entry without an explicit stop. | `false` |

Each start accepts up to 2,048 entries. Maps expose the original key. The loop snapshots the entries on start. The three result names are available as ordinary `<skill.var.…>` placeholders.

```yaml
WashOrders:
  Skills:
  - iterateskill{id=wash;values=["brush","cloth"];skill=WashStep;then=WashDone}

WashStep:
  Skills:
  - message{m="<skill.var.loop-index>. <skill.var.loop-value>"} @self
  - delay 10
  - iterateskill{op=next;id=wash}

WashDone:
  Skills:
  - message{m="Finished."} @self
```
