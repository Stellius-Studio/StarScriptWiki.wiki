## Description

Checks persistent work receipts for the evaluated player. `hasdelivery` defaults to item
deliveries, `hasjob` defaults to jobs, and `hasdeferredwork` searches both.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| id | | Exact receipt ID, or omit to match any. | Any |
| kind | | `delivery`, `job`, or `any`. | Based on condition name |
| state | status | Comma-separated states, or `ANY` to include completed/cancelled receipts. | `PENDING,READY` |

Attributes are literal configuration values. States are described under
[queuedelivery](Skills-Mechanics-queuedelivery).

## Example

```yaml
FirstReward:
  Conditions:
  - hasdeferredwork{id=first-reward;state=ANY} false
  Skills:
  - queuedelivery{id=first-reward;items=DIAMOND} @self
```

The queue also rejects duplicate IDs, independently of this condition.
