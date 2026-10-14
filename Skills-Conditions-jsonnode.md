## Description

Checks a node in a strict JSON document without converting its type. A quoted
number is a string. Explicit JSON `null` exists and matches `type=null`; a
missing path matches neither. Available in both editions.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `value` | JSON text; resolves placeholders at check time. | Required |
| `path` | RFC 6901 pointer, such as `/rewards/0`. Omit to inspect the root. | Root |
| `type` | `exists`, `object`, `array`, `string`, `number`, `boolean` or `null`. | `exists` |

Use `~1` for a slash and `~0` for a tilde inside a key. Array indices are
zero-based; signs and leading zeroes are rejected. Invalid JSON, pointers, types
or missing nodes return false. JSON comments and trailing data are rejected.
Limits are 1 MiB of UTF-8 input, 10,000 value nodes, and nesting depth 32.

Literal values can be checked on either thread. If any attribute uses a
placeholder, the condition must be evaluated on the server's main thread; an
asynchronous check returns false without resolving it. Setting `sync=true` on
the same mechanic alone does not ensure this, since conditions may run before
that mechanic's thread handoff.

## Example

```yaml
CheckPayload:
  Skills:
  - message{m="The first reward is text."} @self ?jsonnode{value=<skill.var.payload>;path=/rewards/0;type=string}
```

Evaluate this example from a synchronous skill context.

## See Also

- [collection](Skills-Mechanics-collection): decode and process JSON data.
- [yamlnode](Skills-Conditions-yamlnode): inspect cached YAML nodes.
