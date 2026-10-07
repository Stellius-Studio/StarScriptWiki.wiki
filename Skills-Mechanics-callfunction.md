## Description

`skillresult` runs another skill and saves its answer in a skill variable. Use it for
reusable calculations, such as asking a pricing skill for the cost of a repair.

Aliases: `callfunction`, `functioncall`. Existing scripts still work. The new name requires
an updated plugin build. Available in StarScript and other Mythic skill lists; the skill
being called must be a StarScript definition with `Returns:`.

## Example

```yaml
Skills:
- skillresult{skill=RepairAmount;arg.base=20;arg.multiplier=2;into=repair}
- |-
  message{m="Repair amount: <skill.var.repair>"} @self
```

This passes `base=20` and `multiplier=2` to `RepairAmount`, saves its answer as `repair`,
and displays it. See [Skills That Give Back a Result](Skills-Functions) for the complete
`RepairAmount` definition and a walkthrough.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| skill | s | Name of the skill to ask for an answer. Accepts placeholders. | Required |
| arg.NAME | | Input to pass, such as `arg.base=20`. The name must appear in the skill's `Parameters:`. | The input's declared default, if any |
| into | var | Skill variable in which to save the answer. | `result` |

To pass a saved value, use `arg.base=$requested`. Lists, items and players are kept as
values when passed with `$variable` or an exact `<skill.var.variable>` placeholder.
Inputs also accept literals and JSON. Unknown inputs are rejected. Inputs are read before
the answer variable is replaced, so `arg.base=$result;into=result` works.

## Results and failures

The called skill sends its answer back with [sendresult](Skills-Mechanics-returnvalue).
It must finish immediately and cannot wait or delay its answer. Its local variable changes
stay inside the call.

`function_success` is `true` or `false`; `function_error` explains failures. These names
are unchanged. On failure or a `void` result, the answer variable is cleared. The calling
skill continues, so check success before using an answer that might be missing.
See [failure handling and limits](Skills-Functions#if-the-skill-cannot-give-an-answer).
