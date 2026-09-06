## Description

Checks item, XP-level and persistent storage currency costs together with the space needed
for item rewards, then commits them on the server thread. Alias: `payandreward`.
Targets an online player; defaults to the caster.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| cost | costs | Item matchers separated by `\|`, each optionally followed by `*N`. | No item costs |
| give | output | Output item tokens separated by `\|`, each optionally followed by `*N`. | No item rewards |
| levels | xp | Nonnegative XP-level cost. | `0` |
| currency | key | StarScript storage key holding a decimal balance. | No currency cost |
| amount | | Nonnegative currency cost. | `0` |
| scope | | Currency owner: `player` or `global`. | `player` |
| preview | | Validate and report `READY` without charging or giving items. | `false` |
| onsuccess | | Named metaskill called for success, including a successful preview. | None |
| onfailure | | Named metaskill called when validation fails. | None |
| var | | Result variable prefix. | `transaction` |

Item tokens use the shared [item rules](Skills-Menus-ItemRules), including provider items,
meta/PDC predicates, retained tools and use-time edits. Quantities must be `1-100000`.
Matching and delivery use the player's 36 main storage slots, including the hotbar.
Armor, offhand and open-menu ingredients are outside this transaction.

All costs and rewards are checked on copies first. Space freed by consumed items can hold
the reward. Missing ingredients, insufficient levels/currency, invalid edits or a full
inventory cause the whole validation to fail. Creative mode does not waive these explicit costs.
Currency uses StarScript storage; it does not debit a Vault balance.

The result is `<skill.var.transaction>`, with `_items`, `_levels` and `_currency` reporting
paid costs, or proposed costs for a preview. Common results are `SUCCESS`, `READY`,
`INSUFFICIENT_ITEMS`, `INSUFFICIENT_XP`, `INSUFFICIENT_CURRENCY`, `INVENTORY_FULL`,
`INVALID_ITEM`, `INVALID_COST`, `INVALID_BALANCE`, and `STALE_STATE`.
Cost/reward fields and callback names accept placeholders. Callbacks keep the original
caster and default to the payment player as target.

This is an all-or-nothing validation and commit during normal server operation. Player
inventory saves and asynchronous storage persistence are separate; this does not promise
crash-atomic transactions across them. Storage writes are persisted in order and flushed
on normal shutdown.

## Example

```yaml
Skills:
- itemtransaction{cost=Crucible:RawOre*2;give=Crucible:RefinedIngot{pdc.int.stellius:quality=5};levels=1;currency=forge_credits;amount=5;onsuccess=OrderComplete;onfailure=OrderFailed} @self
```

Use `OnSuccess` on the [recipe itself](Skills-Menus-RecipeCallbacks) for a reward tied to
GUI completion. An `itemtransaction` started inside a callback is a separate transaction.
