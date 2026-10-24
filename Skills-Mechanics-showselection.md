## Description

`showselection` maps an online WorldEdit/FAWE selection in place, using invisible
glowing packet shulkers by default. Aliases: `previewselection`, `selectionpreview`,
`showworldeditselection`, `showfaweselection`. Requires PacketEvents and either
WorldEdit or FAWE; available in Free and Premium.

The default automatic mode retains up to 32768 selected non-air block
positions, then shows optimized surface detail. Air is excluded. Larger
selections use at most eight bounding corners.
Mapping uses the actual shape, including noncuboid selections. Corner and edge
displays show its bounding box. No real entity or block is created or changed.
This maps the existing selection coordinates; use
[loadschematic](Skills-Mechanics-loadschematic) to show a build elsewhere.

Automatic mapping retains the scanned occupancy on the server and shows
bounded nearby surface detail plus bounding corners. This reduces the number
of shulkers rendered near large selections with the supplied defaults. Use
`optimize=false` for one marker per selected non-air position.

`style=structure` shows a cuboid outline without a block scan. The default
`renderer=auto` tries concealed native structure-block bounds when eligible,
otherwise 12 thin white packet display edges, including for Survival players.
Default `hideanchor=true` requires opaque enclosures; `hideanchor=false`
permits visible native corner anchors. Structure style includes
air and shows the bounding box of noncuboid selections. See
[structure bounds](Skills-Mechanics-showstructurebounds) for renderer options and limits.

## Options

| Option | Aliases | Default | Meaning |
| --- | --- | --- | --- |
| `id` | | `worldedit` | Mapping owner ID. |
| `group` | | `selections` | Mapping group; replacement and cleanup use the exact group/ID. |
| `viewer` | `player` | `caster` | Player seeing markers. A player entity target overrides this. |
| `selectionplayer` | `selector`, `owner` | `viewer` | Player whose selection is read. Also accepts `caster`, `self`, `trigger`, UUID or exact name. |
| `style` | `mode` | `auto` | `auto`/`blocks` uses optimized surface detail; `corners` or `edges`/`outline` uses shulkers; `structure`/`structureblock`/`bounds` displays a cuboid outline. |
| `renderer` | | `auto` | For structure style: `auto` tries native bounds with required visibility/concealment, otherwise display edges; `native` requires vanilla permissions/mode; `display` uses 12 edges for any player. |
| `hideanchor` | `concealanchor` | `true` | Conceal native structure anchors inside opaque enclosures; false permits visible corner anchors. Ignored by display rendering. |
| `maxblocks` | `blocklimit` | `32768` | Non-air threshold, 1 through 32768; excess switches to corners. |
| `optimize` | `optimized` | `true` | Optimize automatic block displays; false restores one marker per non-air position. |
| `surface` | | `true` | Omit positions surrounded by selected non-air blocks on all six sides when optimizing. |
| `merge` | | `true` | Merge eligible groups into scaled markers when optimizing with `scale=1` and supported versions. |
| `maxactive` | | `512` | Active-marker limit for this optimized display, 8 through 32768, including corners and subject to the shared viewer limit. |
| `radius` | | `32` | Optimized detail radius in blocks, 1 through 256. |
| `refresh` | | `10` | Optimized movement/detail update interval in ticks, 5 through 200. |
| `color` | `colour`, `glowcolor` | `YELLOW` | Named shulker glow color; structure style uses vanilla's fixed native colors or white display edges. |
| `scale` | `markerscale` | `1` | Shulker scale, 1/16 through 16; changing it needs server/client 1.20.5+. Does not apply to structure style. |
| `duration` | `ticks`, `time`, `d` | `0` | Marker lifetime in ticks or suffixed duration such as `30s`; zero stays until cleared. |
| `spacing` | `step` | `4` | Explicit edge-marker spacing; automatically grows to fit `maxpoints`. |
| `maxpoints` | `limit` | `128` | Explicit edge-marker limit, 8 through 512; corners are preserved. |
| `oncomplete` | `onready` | empty | Optional skill receiving final automatic-mapping results. |
| `var` | `variable` | `selection` | Result prefix, configured when the skill line loads. |

Other options accept placeholders. Viewer, owner and selection must be online
in the same world. The complete selection must fit supported block coordinates
and world height. Shulker styles share the fake-entity capacity and packet
budgets with the viewer's other fake entities. Structure bounds use fake block
and block-entity packets instead.

## Bounded scanning and delivery

Automatic mapping queues a scan. It scans at most the shared
`WorldEdit.SelectionScanBlocksPerTick` budget each tick (default 4096), retaining
at most 128 pending requests. A new request replaces pending work for its exact
viewer/group/ID. Completed replacements preserve the previous display if the
fake-entity service rejects the new group.

The scan uses corners if it finds more than `maxblocks` non-air positions,
reaches `WorldEdit.SelectionMaxScanBlocks` (default 1048576 inspected bounding
positions), or encounters an unloaded chunk. The latter two outcomes do not
claim a complete non-air count. Mapping never loads chunks. A completed all-air
selection clears the previous markers.

Selection geometry is rechecked before applying results. Changed selections,
world changes, disconnects and script reloads retire stale work and optimized
display sessions. Changing the world's blocks alone does not automatically
remap them; recast when needed.

The new default `FakeVisuals.MaxEntitiesPerPlayer` is 32768. Existing explicit
smaller values, such as 256, still apply. Optimized displays also share a
default 1024-marker limit across the viewer's mapped owners.
`MaxEntityPacketsPerTick` defaults to 256. Positive durations start when the fake-entity service accepts
the completed mapping, and continue while packets wait. Movement updates do
not restart that lifetime. Normal removals are queued too.
Supported protocols bundle at most 512 child packets; older protocols retain
ordered writes and a shared flush. See [Fake visuals](Skills-FakeVisuals).

## Automatic rendering limits

Packet grouping reduces network overhead. Automatic selection mapping also
reduces the number of shulkers the client renders while keeping the complete
scanned occupancy. These settings are enabled by default and apply to
`auto`/`blocks` when `optimize=true`:

- Surface filtering omits positions surrounded by selected non-air blocks on
  all six sides. A solid 32-block cube has 5768 surface positions instead of
  32768 block positions.
- An eligible solid 3-by-3-by-3 group can share one scaled shulker. Merging
  requires marker scale `1` and scale support on the server and client;
  otherwise it uses individual markers.
- Detail is drawn within 32 blocks of the viewer by default, with at most 512
  active markers per display and 1024 shared by their optimized displays.
  Bounding corners reserve slots first and count toward both budgets. Markers
  appear only in chunks already sent to the viewer. Detail follows viewer
  movement and look direction without replacing unchanged markers every tick.
- Glowing fake entities share a private team per viewer and color to reduce
  team creation and removal overhead.

At the configured refresh interval, detail is reconsidered after movement of
at least two blocks, a turn of at least 15 degrees, or changes to visible
chunks or the available marker budget. Nearby forward detail is favored.
Hide, replacement, selection changes, expiry, reload, logout and world changes
stop the old optimized session.

The optimized display is approximate. Merged markers outline several blocks,
and radius or capacity limits can hide surface detail. Markers show occupancy,
not the selected blocks' models. Reusable data from [mapblocks](Skills-Mechanics-mapblocks)
is unaffected. Recast after changing world blocks to refresh the stored
occupancy.

The existing `maxblocks` option controls the non-air scan threshold, rather
than active detail. Explicit `corners` and `edges` styles keep their own limits.
`optimize=false` restores the original one-marker-per-block display, which can
still reduce client frame rate when thousands of shulkers are visible.

Per-cast defaults come from the configuration below. The shared
`MaxActiveMarkersPerPlayer` limit is from 8 through 32768 and cannot be
overridden by a cast. Restart the server after changing these configuration
defaults; `ssreload` does not reload them. Per-cast overrides take effect when
that skill is cast:

```yaml
WorldEdit:
  SelectionOptimization:
    Enabled: true
    SurfaceOnly: true
    MergeCubes: true
    MaxActiveMarkers: 512
    DetailRadius: 32
    RefreshTicks: 10
    MaxActiveMarkersPerPlayer: 1024
```

## Results

For `var=selection`, the immediate automatic result is `_success=true` and
`_status=SCANNING`. Following lines do not wait for completion. `oncomplete`
receives a separate copy of the incoming skill metadata with final results;
the original cast's variables are not updated later. Superseded or explicitly
cancelled requests do not run their old callback.

| Variable | Meaning |
| --- | --- |
| `selection_success`, `selection_error` | Accepted request/result and error code. |
| `selection_status` | `SCANNING`, `COMPLETE`, or `FAILED`. |
| `selection_mode` | Final `BLOCKS`, `CORNERS`, `EDGES`, or `STRUCTURE`. |
| `selection_reason` | `OPTIMIZED` for optimized detail; `DETAIL_LIMIT` when candidates are omitted; `BLOCK_LIMIT`, `SCAN_LIMIT` or `CHUNK_NOT_LOADED` for fallback corners; `EXPLICIT` for explicit styles; empty for complete unoptimized blocks. |
| `selection_count` | Initially accepted marker count; for `STRUCTURE`, native box count or 12 display edges. |
| `selection_renderer` | `NATIVE` or `DISPLAY` for structure style. |
| `selection_source_count` | Selected non-air positions from a complete block scan. |
| `selection_surface_count` | Exposed positions in the scanned occupancy when optimizing; otherwise the source count. |
| `selection_candidate_count` | Candidate markers after merging. |
| `selection_merged_count` | Markers representing merged 3-by-3-by-3 groups. |
| `selection_active_count` | Initially accepted markers, including bounding corners. |
| `selection_partial` | Some candidate detail was omitted by distance, visibility or capacity limits. |
| `selection_optimized` | Automatic detail optimization was applied. |
| `selection_scanned` | Bounding positions inspected, including air and positions outside the shape. |
| `selection_world`, `selection_type` | Selected world and region type. |
| `selection_minx/miny/minz/maxx/maxy/maxz` | Inclusive block bounds. |
| `selection_ticks`, `selection_spacing` | Lifetime and explicit edge spacing. |

Completion reports acceptance by the fake visual queue, not client delivery.
Result counts describe the initial display. Viewer movement updates its detail
without mutating the callback's variables or calling `oncomplete` again.
With `optimize=false`, source, surface and candidate counts equal the complete
non-air marker count; merged count is zero, and both flags are false. Corner
fallbacks report zero source, surface, candidate and merged counts, using
`selection_reason` to explain why the full mapping was not completed.
Structure style completes synchronously with `selection_reason=EXPLICIT`
and `selection_scanned=0`. `selection_active_count` is zero for native bounds
or 12 for display edges. It does not run
`oncomplete`. Non-air scan limits and shulker optimization options do not
apply; the chosen renderer's visibility limits still do.
Renderer and count variables describe the initial acceptance; later automatic
renderer switches do not update those original variables.
Typical failures include `SELECTION_INCOMPLETE`, `WORLD_MISMATCH`,
`SELECTION_CHANGED`, `PREVIEW_CHANGED`, `SELECTION_PLAN_FAILED`, `INVALID_TARGET`, `INVALID_CONFIG`, and `PREVIEW_REJECTED`.
A newer accepted entity API replacement or clear with the same viewer/group/ID
invalidates the scan and reports `PREVIEW_CHANGED`; unrelated owners and
rejected replacements leave it intact.
Packet markers have client-visible collision outlines; server interactions
continue using real world blocks, and fake-entity interactions are intercepted.

## Examples

```yaml
MapMySelection:
  Skills:
  - showselection{id=editing;color=YELLOW;oncomplete=SelectionMapped} @self ~onWorldEditSelectionComplete ?hasworldeditselection{complete=true}

HideClearedSelection:
  Skills:
  - hideselection{id=editing} @self ~onWorldEditSelectionClear

SelectionMapped:
  Skills:
  - message{m="Mapped <skill.var.selection_count> markers using <skill.var.selection_mode>"} @self

ShowCornersOnly:
  Skills:
  - showselection{style=corners;color=AQUA;duration=20s} @self

ShowNearbyDetail:
  Skills:
  - showselection{id=editing;maxactive=256;radius=24} @self ~onWorldEditSelectionComplete ?hasworldeditselection{complete=true}

ShowEverySelectedBlock:
  Skills:
  - showselection{id=editing;optimize=false} @self

ShowSelectionOutline:
  Skills:
  - showselection{id=editing;style=structure} @self ~onWorldEditSelectionComplete ?hasworldeditselection{complete=true}
```

Use `mechanic{...} @targeter ~onTrigger{...} ?condition{...}`. Triggers follow
the skill and targeter on the same line; inline conditions follow the trigger.

See [selection triggers](Skills-Triggers-worldeditSelection),
[getworldeditselection](Skills-Mechanics-getworldeditselection), and
[hideselection](Skills-Mechanics-hideselection).
