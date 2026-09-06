## Description

Returns a value from an active [callfunction](Skills-Mechanics-callfunction) call and ends
that function. The caller continues. This requires a function call; it is not a general
return from a native `skill{s=...}` cast.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| value | v | Literal, JSON, placeholder or native `$variable` to return. | No value |
| expression | | Mythic numeric expression; takes precedence over `value`. | None |

The result must convert to `Returns:`. A conversion failure ends the function and reports
an error to its caller. Use no value with `Returns: void`.

## Examples

```yaml
Skills:
- 'returnvalue{expression="<skill.var.param-amount>*2"}'
```

```yaml
Skills:
- returnvalue{value=$filtered_items}
```

See [Functions](Skills-Functions) for parameter definitions and timing rules.
