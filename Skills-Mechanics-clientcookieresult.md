## Description

Reads a retained result for the evaluated player and id into a skill variable.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| id | Caller id; supports placeholders. | default |
| field | state, value, error, request, key, found, bytes, or id. | state |
| var | Skill variable receiving the result. | cookie-result |

## Examples

```yaml
Skills:
- clientcookieresult{id=preference;field=value;var=preference} @self
```

See [Client cookies](Skills-ClientCookies) for callback variables, limits, states, support, and cleanup.
A missing retained result has state `MISSING` and empty value fields.

## Aliases

None.
