## Description
Fires when a player breaks a block (`BlockBreakEvent`). The target is the broken block's
location.

This fires **before any drops are computed**, so there's no item list here to edit (see
[`~onBlockDropItem`](Skills-Triggers-blockDropItem) for that). What this trigger DOES let you
control, via the event's own live reference (`event-block-break-object`), is coarser:
[`cancelblockbreak`](Skills-Mechanics-cancelblockbreak) prevents the block from breaking at all,
and [`cancelblockdrops`](Skills-Mechanics-cancelblockdrops) lets it break while suppressing its
own vanilla drops/experience.


## Config
| Attribute       | Description                                                             | Default |
|-----------------|------------------------------------------------------------------------------|---------|
| block (aliases `blocks`, `b`) | [Block matcher](Skills-Scripts#block-matcher-filters) on the broken block (e.g. `DIAMOND_ORE,DEEPSLATE_DIAMOND_ORE`) | any     |


## Skill Variables
| Variable                 | Description                  |
|----------------------------|------------------------------------|
| `event-block`               | The broken block's material name    |
| `event-block-break-object`  | The live `BlockBreakEvent` reference, used by [`cancelblockbreak`](Skills-Mechanics-cancelblockbreak)/[`cancelblockdrops`](Skills-Mechanics-cancelblockdrops) |


## Examples
```yaml
OreAlert:
  Cooldown: 5
  Skills:
  - message{m="<aqua>You mined <skill.var.event-block>!"} @self ~onBlockBreak{block=DIAMOND_ORE,DEEPSLATE_DIAMOND_ORE}
  - sound{s=entity.player.levelup;volume=1;pitch=1.5} @trigger
```


```yaml
# Silk-touch-only mining node: block breaks, but drops nothing on its own -
# the following line gives the real reward instead.
Skills:
- cancelblockdrops{drops=false;exp=false} ~onBlockBreak{block=DEEPSLATE_DIAMOND_ORE}
- giveitem{item=DIAMOND} @trigger ~onBlockBreak{block=DEEPSLATE_DIAMOND_ORE}
```


## See Also
- [blockPlace](Skills-Triggers-blockPlace): the placement equivalent.
- [`~onBlockDropItem`](Skills-Triggers-blockDropItem): fires after this, once drops actually exist, for editing the drop list itself.
- [`cancelblockbreak`](Skills-Mechanics-cancelblockbreak): prevent the block from breaking at all.
- [`cancelblockdrops`](Skills-Mechanics-cancelblockdrops): let the block break, but suppress its vanilla drops/exp.
