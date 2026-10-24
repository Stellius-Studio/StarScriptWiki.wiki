## Description

`showstructurebounds` displays a viewer-only cuboid outline. Aliases: `structurebounds`, `showbounds`,
`showboundingbox`. Requires PacketEvents; available in Free and Premium without
WorldEdit or FAWE.

By default, eligible viewers receive native bounds when their anchors can be
concealed; otherwise the outline uses 12 thin white packet `BLOCK_DISPLAY` edges, including in
Survival. Real world blocks, game mode and permissions are unchanged. Use
[showselection](Skills-Mechanics-showselection) with `style=structure` to read
an online WorldEdit/FAWE selection's bounding box directly.

## Renderers

| Renderer | Behavior |
| --- | --- |
| `auto` | Tries native bounds for eligible Creative viewers or Spectators; uses display edges if native visibility or required anchor concealment is unavailable. |
| `native` | Requires Creative game-master permissions or Spectator and, by default, concealed anchors; failures return `VIEWER_MODE` or `ANCHOR_NOT_HIDDEN`. |
| `display` | Uses 12 packet block-display edges for any player, including Survival and Adventure. |

Display edges are fixed white and 1/8 block thick, use the shared fake-entity capacity and delivery
budget, and require no fake block anchors. They form one outline without
48-block tiling or interior seams, with at most 4096 block cells per axis.
World-height and coordinate limits still apply. Native lines use vanilla's
fixed colors, including its axis guides;
`color` and shulker scale options do not customize either renderer.
Viewing angle, occlusion by world geometry and distance affect how clearly
display edges can be seen.

Native rendering requires fake `STRUCTURE_BLOCK` anchors. Default
`hideanchor=true` searches inside each tile for an existing fully opaque
block enclosed by six fully opaque neighbors, using the viewer's effective
block states through StarScript. Only loaded chunks already sent to that
viewer are checked. Negative structure offsets keep the exact bounds unchanged.
The search sends no cover blocks and does not load chunks.

If any tile cannot conceal its anchor within the bounded search, `auto` falls
back to display edges for the entire outline. Explicit `native` returns
`ANCHOR_NOT_HIDDEN` and preserves the accepted display. `hideanchor=false`
permits the original visible corner anchors; `display` ignores the flag.
The center/coarse-grid search checks at most 125 candidate positions per tile
and 4096 distinct block states per cast, rather than every block.

Concealed anchors are rechecked while active. An uncovered anchor triggers a
new hidden-placement attempt or automatic display fallback; explicit `native`
clears if it cannot remain hidden. Failed automatic repair or fallback also
clears the exposed native bounds. Shared work budgets delay rechecks, so world
changes can expose the model between checks. Other plugins' packet overlays
can also defeat the expected enclosure.
This is block occlusion rather than guaranteed model invisibility. Enclosure
checks share a global 64-anchor allowance per tick and wait at least 10 ticks between
full cycles. After a concealment fallback, recast following world or chunk
changes to search again; a mode
eligibility change can also trigger a new attempt.

The fake anchor must remain until the native outline is removed. Replacing
it with air removes its outline. Client collision prediction can reflect the
fake block while the server uses the real world. Each anchor's outline uses
vanilla's 96-block rendering distance from its center.

Native boxes span at most 48 blocks along each axis. Larger cuboids are partitioned,
with visible interior seams. The native limit is 256 boxes per cast. Both
renderers share a 256-part limit across the viewer's bounds owners: one part
per native box or display edge, so each display outline costs 12 parts.

`auto` checks eligibility every 10 ticks and switches renderers when needed,
preserving the remaining lifetime. Eligibility switches must satisfy the new renderer's
size and capacity limits; rejected switches keep the accepted display.
Explicit `native` bounds clear when eligibility is lost.

## Options

| Option | Aliases | Default | Meaning |
| --- | --- | --- | --- |
| `id` | | `bounds` | Bounds owner ID. |
| `group` | | `bounds` | Bounds owner group; recasting the same viewer/group/ID replaces its display. |
| `viewer` | `player` | `caster` | Player seeing the bounds. |
| `renderer` | | `auto` | `auto`, `native` or `display`. |
| `hideanchor` | `concealanchor` | `true` | Conceal native anchors within existing opaque blocks; false permits visible corner anchors. Ignored by display rendering. |
| `corner1`, `corner2` | `pos1`, `pos2` | empty | Inclusive corners in `x,y,z` form; decimal coordinates are floored. |
| `region` | `zone` | empty | Existing StarScript region; its minimum is inclusive and maximum exclusive. |
| `size` | `dimensions` | empty | Positive integer dimensions `x,y,z`, based on a location target or skill origin. |
| `offset` | | `0,0,0` | Integer offset `x,y,z` from that target/origin. |
| `world` | | inferred | Region world or target/origin world, falling back to the viewer's world. |
| `duration` | `ticks`, `time`, `d` | `0` | Lifetime in ticks or suffixed duration such as `30s`; zero lasts until cleared. |
| `var` | `variable` | `bounds` | Result prefix, configured when the skill line loads. |

Other inputs accept placeholders. Supply corners, a region, or size/offset.
Sources cannot be combined, and a nonzero offset applies only to size/origin
bounds. Regions include each block cell intersecting their inclusive-minimum,
exclusive-maximum box. Size/origin bounds floor the reference location first.
Use a location targeter or no targeter; the show mechanic does not accept
entity targeters such as `@self`. Select its recipient with `viewer`.
The viewer must be in the bounds' world. Standalone bounds stay at the cast's
coordinates; recast after moving the origin or editing the region.
Hiding, expiry, reload, logout, world changes and respawn remove the bounds,
restoring native anchors or removing display entities. Native anchors share
the viewer's fake-block capacity and packet-delivery budgets.

## Results

For `var=bounds`, results include `_success`, `_error`, `_mode`, `_renderer`, `_count`,
`_ticks`, `_world` and `_minx/_miny/_minz/_maxx/_maxy/_maxz`. Successful mode is
`STRUCTURE`, and `_renderer` is `NATIVE` or `DISPLAY`. `_count` counts native
boxes or the 12 display edges, rather than selected blocks. Success means
queue acceptance; the chosen renderer's visibility rules still apply.
Results describe the initially accepted renderer/counts and are not mutated
by later automatic renderer changes. Failures include `VIEWER_MODE`,
`WORLD_MISMATCH`, `WORLD_NOT_FOUND`, `REGION_NOT_FOUND`, `WORLD_HEIGHT`,
`INVALID_BOUNDS`, `INVALID_CONFIG`, `INVALID_RENDERER`, `ANCHOR_NOT_HIDDEN`, `DISPLAY_SIZE_LIMIT`,
`BOX_LIMIT` and `PREVIEW_REJECTED`.
Invalid or rejected replacements preserve the previous
accepted display.

## Examples

```yaml
ShowBuildBounds:
  Skills:
  - showstructurebounds{id=build;size="32,16,24";offset="0,1,0";time=30s} @origin

ShowCornerBounds:
  Skills:
  - showstructurebounds{id=build;world=world;corner1="10,64,10";corner2="41,79,33"}

ShowRegionBounds:
  Skills:
  - showstructurebounds{id=build;region=building-zone}

ShowDisplayBounds:
  Skills:
  - showstructurebounds{id=build;renderer=display;size="96,16,96";time=30s} @origin

ShowVisibleNativeAnchor:
  Skills:
  - showstructurebounds{id=build;renderer=native;hideanchor=false;size="32,16,24"} @origin

HideBuildBounds:
  Skills:
  - hidestructurebounds{id=build} @self
```

See [hidestructurebounds](Skills-Mechanics-hidestructurebounds),
[showselection](Skills-Mechanics-showselection), and
[fake visuals](Skills-FakeVisuals).
