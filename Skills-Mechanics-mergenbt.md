## Description
Merges a full raw NBT compound string (SNBT syntax, e.g.
`{flag:1b,count:7}` with `custom=true`) into the resolved item. Use
this instead of `setnbt` when you need to write more than one tag, or nested/list values, in
a single mechanic call.


## Attributes
| Attribute | Aliases | Description                                                                          | Default |
|-----------|---------|-------------------------------------------------------------------------------------------|---------|
| compound  |         | The NBT compound, in SNBT string syntax                                                     | none (required) |
| custom    |         | `true` merges into StarScript's own custom NBT sub-compound instead of the item's real vanilla components | false |
| slot      |         | Which item to affect: see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |


## Examples
```yaml
Skills:
- mergenbt{custom=true;compound="{flag:1b,count:7}"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem): the full `slot=` reference, and how to target the item that triggered a script.
