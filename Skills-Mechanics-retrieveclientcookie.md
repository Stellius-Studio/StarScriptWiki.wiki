## Description

Starts a client-cookie retrieval and returns immediately. Completion work belongs in a callback.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| key | Required explicit namespaced key. | Required |
| id | Caller id; replaces the previous valid request under this player/id. | default |
| encoding | utf8 or base64 output. | utf8 |
| timeout | Deadline in seconds, 1–120. | 10 |
| onsuccess | Named callback; an absent cookie is also successful. | None |
| onerror | Named failure callback. | None |
| ontimeout | Named deadline callback. | None |

## Examples

```yaml
Skills:
- retrieveclientcookie{key=starscript:preference;id=preference;onsuccess=ApplyPreference;onerror=PreferenceError;ontimeout=PreferenceTimeout} @self
```

See [Client cookies](Skills-ClientCookies) for callback variables, limits, states, support, and cleanup.
A missing retained result has state `MISSING` and empty value fields.

## Aliases

None.
