## Description

Evaluates a typed value in the current cast. Use `value` or `v` to pass a literal, a placeholder, or a typed variable such as `$saved`.

The condition fails for a missing value, `false`, numeric zero, an empty list or map, or empty text. Text `false` and `null` are case-insensitive, and text that represents zero also fails.

```yaml
Conditions:
- valuetruthy{value=$completedWork} true
```
