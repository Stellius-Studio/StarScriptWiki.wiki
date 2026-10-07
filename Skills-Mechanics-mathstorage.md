## Description

Durably adds, takes or sets a decimal storage value with optional bounds. Uses the
[storage transaction engine](Skills-Mechanics-storagetransaction).

```yaml
Skills:
  - mathstorage{owner=var:arg-player;key=credits;op=add;amount=12.50;min=0;max=1000000;var=credit}
  - |-
    message{m="Result: <skill.var.credit>, balance: <skill.var.credit_0>"} @self
```

| Attribute | Description | Default |
| --- | --- | --- |
| owner | caster, global, UUID, group:name, or var:NAME. | caster |
| key | Placeholder-aware storage key. | Required |
| op | add, take or set. | add |
| amount | Nonnegative decimal. `take` subtracts it. | 0 |
| min / max | Inclusive final-value bounds. An empty value removes that bound. | min=0; no max |
| id | Optional durable idempotency key. | None |
| var | Result prefix; `_0` contains the resulting balance after success. | storage |

Absent balances start at zero. Invalid existing numbers, insufficient balances and values
above the maximum fail without writing. All other result and retry rules are shared with
`storagetransaction`. For arbitrary signed deltas use an `add` transaction entry.
