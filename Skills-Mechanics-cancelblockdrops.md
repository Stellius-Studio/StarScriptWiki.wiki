## Description
Lets a block break normally while suppressing its vanilla item drops and/or experience, from a
script bound to [`~onBlockBreak`](Skills-Triggers-blockBreak), via the trigger's own live event
reference (`event-block-break-object`). Only meaningful on that trigger; no-ops (reports
`CONDITION_FAILED`) anywhere else.

Unlike [`cancelblockbreak`](Skills-Mechanics-cancelblockbreak), the block still actually breaks —
only its own vanilla output is withheld, typically paired with `giveitem`/a custom reward on the
same or a following line for scripts that want full control over what a block gives.

**Important:** suppressing drops here (`drops=false`) means
[`~onBlockDropItem`](Skills-Triggers-blockDropItem) never fires afterward at all for this break —
confirmed from real Paper source, the event is gated behind `BlockBreakEvent#isDropItems()`. So
this is **not** a way to combine with [`addlootitem`](Skills-Mechanics-addlootitem) on
`~onBlockDropItem` for the same break. If you want to replace what drops rather than suppress it
outright, skip this mechanic and edit the drop list directly on `~onBlockDropItem` instead (see
its page for a worked Fortune-scaling example).

Enchant-specific behavior (e.g. "only suppress if the tool lacks Silk Touch") isn't a config field
here — gate it with a `?condition` on the skill line instead, such as MythicMobs' own
`hasEnchant`.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| drops     | `false` suppresses the block's vanilla item drops. | `true` |
| exp       | `false` suppresses dropped experience. | `true` |


## Examples
```yaml
# Custom drop only - block breaks, but vanilla gives nothing on its own.
Skills:
- cancelblockdrops{drops=false} @trigger ~onBlockBreak{block=MELON}
- giveitem{item=MELON_SLICE;amount=9} @trigger ~onBlockBreak{block=MELON}
```

```yaml
# Break normally, keep the drop, but no XP from this block.
Skills:
- cancelblockdrops{exp=false} ~onBlockBreak{block=DIAMOND_ORE}
```


## See Also
- [`cancelblockbreak`](Skills-Mechanics-cancelblockbreak) — prevent the block from breaking at all, instead of just suppressing its output.
- [`~onBlockBreak`](Skills-Triggers-blockBreak) — the trigger this mechanic requires.
- [`~onBlockDropItem`](Skills-Triggers-blockDropItem) / [`addlootitem`](Skills-Mechanics-addlootitem) / [`removelootitem`](Skills-Mechanics-removelootitem) — edit rather than suppress a block's drops.
