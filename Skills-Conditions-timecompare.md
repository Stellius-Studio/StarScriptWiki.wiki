## Description
Compares two epoch-second values (placeholders resolved per-cast, e.g. `<script.unixtime>` or a
stored timestamp var). Uses a SEPARATE `operator=` field rather than the inline-comparator
convention `viewdistance`/`ping`/`clientversion` use, since `value=` here is expected to hold a
placeholder token, which itself starts with `<`, colliding with an inline `<`/`<=` comparator
symbol.

Common use: expiry/cooldown checks against a stored timestamp. See
[Placeholders](Skills-Placeholders) for `<script.unixtime>`/`<script.time>`.


## Attributes
| Attribute | Aliases | Description                                                  | Default |
|-----------|---------|-----------------------------------------------------------------|---------|
| value     |         | Left-hand epoch-second value (placeholder or literal number)    | (empty) |
| against   |         | Right-hand epoch-second value (placeholder or literal number)   | 0       |
| operator  | op      | One of `>=`, `<=`, `>`, `<`, `==`                                | `==`    |


## Examples
```yaml
# Expiry check - true if the stored expiresAt has already passed.
Skills:
- message{m="Buff expired"} @trigger ?timecompare{value=<script.storage.expiresAt>;against=<script.unixtime>;operator=<}
```

```yaml
# Cooldown gate - only allow again 60s after the stored lastUsed.
Skills:
- setvar{var=now;value=<script.unixtime>} @trigger
- skill{s=DoTheThing} @trigger ?timecompare{value=<script.storage.lastUsed>;against=<skill.var.now>;operator=<=}
```


## Aliases
None.


## See Also
- [Placeholders](Skills-Placeholders): `<script.unixtime>` / `<script.time>`.
