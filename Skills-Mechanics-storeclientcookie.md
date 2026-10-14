## Description

Stores a client cookie without waiting for a client acknowledgement.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| key | Required explicit namespaced key. | Required |
| id | Caller id, 1–64 characters from letters/numbers/underscore/dot/colon/hyphen. | default |
| value | Payload; placeholders resolve for the requested player. | Empty |
| encoding | utf8 or base64. | utf8 |
| onsuccess | Named callback after send. | None |
| onerror | Named callback if the request cannot be sent. | None |

## Examples

```yaml
Skills:
- storeclientcookie{key=starscript:preference;value=rain;id=preference} @self
```

See [Client cookies](Skills-ClientCookies) for callback variables, limits, states, support, and cleanup.
A missing retained result has state `MISSING` and empty value fields.

## Aliases

None.
