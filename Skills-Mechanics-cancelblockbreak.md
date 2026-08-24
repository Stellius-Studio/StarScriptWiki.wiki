## Description
Prevents the block from breaking at all, from a script bound to
[`~onBlockBreak`](Skills-Triggers-blockBreak), via the trigger's own live event reference
(`event-block-break-object`). Only meaningful on that trigger; no-ops (reports
`CONDITION_FAILED`) anywhere else.

The block remains, nothing drops, no durability/exp is spent. No config — always cancels; gate
it behind a `?condition` on the skill line for conditional cancellation (e.g. only for players
without a permission node). To let the block break while only suppressing its vanilla
drops/experience, see [`cancelblockdrops`](Skills-Mechanics-cancelblockdrops) instead.


## Config
No config.


## Examples
```yaml
# Protected block - break attempts do nothing.
Skills:
- cancelblockbreak ~onBlockBreak{block=BEDROCK}
```

```yaml
# Conditional cancellation via a condition on the line.
Skills:
- cancelblockbreak @trigger ~onBlockBreak{block=SPAWNER} -hasPermission{node=admin.spawner.break}
```


## See Also
- [`cancelblockdrops`](Skills-Mechanics-cancelblockdrops) — let the block break, but suppress its vanilla drops/exp instead of preventing the break.
- [`~onBlockBreak`](Skills-Triggers-blockBreak) — the trigger this mechanic requires.
- [`~onBlockDropItem`](Skills-Triggers-blockDropItem) — fires after this, once drops actually exist, for editing the drop list itself.
