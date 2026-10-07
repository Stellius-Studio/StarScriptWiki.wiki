## Description

Moves a positive decimal amount between two storage owners in one durable transaction.
The debit and credit commit together, or neither changes.

```yaml
Skills:
  - transferstorage{from=caster;to=var:arg-player;key=credits;amount=<skill.var.arg-amount>;min=0;max=1000000;var=payment}
  - |-
    message{m="Payment result: <skill.var.payment>"} @self
```

| Attribute | Description | Default |
| --- | --- | --- |
| from / to | Owners: caster, global, UUID, group:name, or var:NAME. Must differ. | from=caster; to required |
| key | Storage key shared by both accounts. | Required |
| amount | Strictly positive decimal amount. | Required |
| min / max | Inclusive bounds for both resulting balances. | min=0; no max |
| id | Optional durable idempotency key. | None |
| var | Result prefix. `_0` is the sender balance and `_1` the recipient balance after success. | storage |

See [transaction results and persistence](Skills-Mechanics-storagetransaction). Use a general
transaction when transferring between different keys or when additional conditions must be
part of the same commit.
