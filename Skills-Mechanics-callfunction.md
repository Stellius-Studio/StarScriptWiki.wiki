## Description

Calls a [typed StarScript metaskill](Skills-Functions) with `Returns:` and stores its result.
Alias: `functioncall`. Available in StarScript and other Mythic skill lists.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| skill | s | Function name; accepts placeholders. | Required |
| arg.NAME | | Named input, such as `arg.amount=5`; accepts literals, JSON, `$variable` and placeholders. | Declared function default |
| var | into | Destination skill variable name. | `result` |

An exact `$variable` or `<skill.var.variable>` retains its item, player, list or map type.
Unknown arguments are rejected. Inputs resolve before replacing the destination, so
`arg.amount=$result;var=result` is allowed.

The mechanic sets `function_success` to `true` or `false`, and `function_error` to an
explanation on failure. Calls are synchronous and use isolated skill variables. See
[Functions](Skills-Functions) for timing and side-effect behavior.

## Example

```yaml
Skills:
- callfunction{skill=RepairAmount;arg.base=20;arg.multiplier=2;var=repair}
```

The complete `RepairAmount` definition is on [Functions](Skills-Functions).
