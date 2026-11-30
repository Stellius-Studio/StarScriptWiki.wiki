## Description

Fires before ordinary block formation, such as concrete powder hardening, water freezing or lava solidifying. The origin and default location target are the block that would change. Entity-caused formation, including Frost Walker, snow-golem trails and wither roses, is excluded by default. Set `includeentity=true` to include these events. Block spreading is handled by [blockSpread](Skills-Triggers-blockSpread). Works on **Paper and Spigot**. There is no player actor.

Cancellation prevents this proposed formed state from being applied. It does not undo the action that caused formation, such as placing neighboring water, or stop future formation attempts.

Starting with StarScript 1.1.3.6, Free and Premium scripts can use
[`setblockform`](Skills-Mechanics-setblockform) to change the pending material
of an eligible water/lava stone or cobblestone generator. Run it inline,
normally with `priority=HIGHEST;sync=true;ignorecancelled=true`, without
`cancel=true` or a delay. Other kinds of block formation still fire this
trigger but do not qualify for that mechanic.

The cancellation flag is applied synchronously after trigger filters match, before skill conditions and before any `delay=`. A delayed skill body cannot later veto a completed native operation.

See the [BlockFormEvent API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/BlockFormEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block / blocks / b | [Block matcher](Skills-Scripts#block-matcher-filters) for the event block. | any |
| newBlock / result | Comma-separated material names for the proposed formed state. | any |
| newBlockData | [Block matcher](Skills-Scripts#block-matcher-filters) for the proposed state. Combine it with `newBlock` to require both filters. | any |
| includeentity | Also listen for formations caused by entities, such as Frost Walker and snow-golem trails. | `false` |
| cancel | Apply the native cancellation flag when the filters match. | `false` |
| sync / inline | Run the skill during the event when `true`; `false` defers it one tick. Required to remain inline for `setblockform`; a positive `delay` also defers execution. | `true` for this trigger |

Material and direction lists ignore case. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-block` | Existing event-block material. |
| `event-block-object` | Actual event block. |
| `event-block-data` | Existing block data as text. |
| `event-block-present` | Whether the event block exists; true for these native events. |
| `event-block-world` | World name. |
| `event-block-x / event-block-y / event-block-z` | Event-block coordinates. |
| `event-block-location-object` | Event-block location. |
| `event-block-form-object` | Live native formation event. `setblockform` accepts it only inside this event's active inline binding. |
| `event-new-block` | Proposed block material. |
| `event-new-data` | Proposed block data as text. |
| `event-new-state-object` | Proposed block-state object before application. |

Material/data strings and scalar existing-block values are snapshots from
context extraction. They do not refresh when `setblockform` changes the live
`event-new-state-object`. `event-block-object` is a live Bukkit block
reference; the proposed state is separate from the current world block.
Holding an event or state object after the binding returns does not allow a
later `setblockform` cast to modify the formation.

## Examples

```yaml
Skills:
- message{m="<yellow>Concrete attempted to harden."} @PlayersInRadius{r=12} ~onBlockForm{block=WHITE_CONCRETE_POWDER;newBlock=WHITE_CONCRETE;cancel=true}
```

```yaml
IronGenerator:
  Skills:
  - setblockform{material=IRON_ORE} ~onBlockForm{block=WATER,LAVA;result=COBBLESTONE,STONE;priority=HIGHEST;sync=true;ignorecancelled=true}
```

The generator example applies to every matching formation. See
[`setblockform`](Skills-Mechanics-setblockform) for world filtering, weighted
output, material restrictions and island upgrade checks.

A binding can inspect the proposed block data, including for entity-caused formation.

```yaml
Skills:
- message{m="Two layers of snow are forming."} @PlayersInRadius{r=12} ~onBlockForm{includeentity=true;newBlockData=minecraft:snow[layers=2]}
```
