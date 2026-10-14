## Description

Checks the retained cookie-request state for the evaluated player and caller id.
`Conditions:` checks the caster; `TargetConditions:` checks target players.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| id | Caller id; supports placeholders. | default |
| state | Exact state, case-insensitive; supports placeholders. | SUCCESS |

## Examples

```yaml
Conditions:
- clientcookiestate{id=preference;state=PENDING} true
```

An unknown, expired, or cleaned-up request has state `MISSING`. See
[Client cookies](Skills-ClientCookies) for supported states, callbacks, limits and cleanup.

## Aliases

None.
