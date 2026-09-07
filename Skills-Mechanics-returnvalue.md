## Description

`sendresult` sends an answer back to [skillresult](Skills-Mechanics-callfunction) and stops
the called skill. The calling skill then continues with that answer.

Alias: `returnvalue`. Existing scripts still work. The new name requires an updated plugin
build. This mechanic is for skills run through `skillresult` or its aliases; it is not a
general stop command for ordinary `skill{s=...}` calls.

## Example

```yaml
RepairAmount:
  Parameters:
    base: int
  Returns: int
  Skills:
  - 'sendresult{expression="<skill.var.param-base>*2"}'
```

Calling this with `skillresult{skill=RepairAmount;arg.base=20;into=repair}` saves `40`
as `repair`. Any lines after `sendresult` in `RepairAmount` are skipped.

To send back an existing value, including a list, use `sendresult{value=$filtered_items}`.
For the complete caller example, see [Skills That Give Back a Result](Skills-Functions).

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| value | v | Answer to send back: a value, JSON, placeholder or `$variable`. | No value |
| expression | | Numeric calculation to send back. Used instead of `value` when both are set. | None |

The answer must match the skill's `Returns:` type, or be convertible to it. A conversion
failure stops the called skill and reports an error to the caller. With `Returns: void`,
use `sendresult` without a value. Answers must be ready immediately; see the
[timing rules](Skills-Functions#advanced-behavior-and-limits).
