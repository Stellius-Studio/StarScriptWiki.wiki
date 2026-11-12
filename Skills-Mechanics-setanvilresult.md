## Description
Overrides the result item of an in-progress vanilla anvil combine while a
[`anvilPrepareMench`](Skills-Triggers-anvilPrepareMench) trigger's skill is executing. Only
meaningful inside a skill bound to that trigger; outside its execution window (e.g. called from
an unrelated skill) this mechanic no-ops and fails.

Keep the result change synchronous: use `~onAnvilPrepareMench{sync=true}` and call this mechanic
before any delay. A deferred trigger, delayed skill line, or retained event from an earlier cast
cannot change the result after the provider has committed it.

The `item` token accepts an optional `*N` count, such as `item=IRON_INGOT*4`.
The anvil result preview uses that count. Without a suffix, the resolved item's stack size
is retained.


## Attributes
| Attribute | Aliases | Description                                                                    | Default |
|-----------|---------|--------------------------------------------------------------------------------|---------|
| item      | i, material, mat, m, type, t | The replacement result item: a vanilla material name or a prefixed custom-item token (e.g. `NETHERITE_SWORD`, `MythicItem:foo`) | none (required) |


## Examples
```yaml
Skills:
- setanvilresult{item=NETHERITE_SWORD} @self ~onAnvilPrepareMench{sync=true}
```

```yaml
Skills:
- setanvilresult{item=mythic:cursebreaker_blade} @self ~onAnvilPrepareMench{sync=true}
```


## Aliases
None.
