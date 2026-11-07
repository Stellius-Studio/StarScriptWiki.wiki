# Particle skills in the model preview

Available in **StarScript Premium 1.1.6.0 and newer**. Open **Textures → Animation preview**
to inspect a captured skill's particle effects alongside a model, or without a model.

## Preview a skill

1. Open the skill's YAML in the editor. Unsaved drafts can be previewed.
2. Open **Textures → Animation preview → Skill effects**.
3. Choose **Current editor draft** or **Workspace sources**, then **Capture sources**.
   Workspace capture includes dependent skills available to the source collector.
4. Choose a **Captured skill**. Set caster/target position, facing and health, plus
   **Observe ticks** and **Random seed**. Choose vanilla sprites or an explicit resource-pack override.
5. Click **Preview skill**. Inspect **Simulation coverage**, then play, pause, seek or change speed.
   **Fit effects** frames the particle locations. A loaded model is optional.
6. Use **Render GIF** to capture a selected tick range, or **Open skill simulation draft**
   to continue in Scenario Lab with the captured source, scene and assets.

Preview runs against isolated fixtures. It does not dispatch a live skill, save a source file
or reload MythicMobs. The separate **Live skill** workflow keeps its existing explicit cast action.

The observed duration bounds simulated execution. Increase **Observe ticks** to include late
emissions and particle tails; recorded playback normally ends at the observation tick. GIF
export keeps its existing 10-second/200-frame limit.

## Timing and supported visuals

The same absolute tick drives particles and model playback. Scrubbing backward reconstructs
the same seeded particles; it does not accumulate emitters from earlier playback. Delays,
repeats, intervals and metaskill calls use Scenario Lab's existing execution model.

Supported particle attributes include count, spread, speed, Y offset, dust color, dust color
transition and size. The native `particles` aliases are accepted. `@geometry` and `@imagemap`
use bounded batched locations, including centers, transforms, per-cast numeric placeholders
and the supported sort/skip/limit options. Geometry uses the same Java sampling implementation
as the runtime targeter. Unsupported selectors, mechanics or options remain visible in coverage.

Models can follow recorded `model`/`state` changes when their definitions and geometry are
captured. Choosing an authored animation manually overlays it on the same preview clock.
The model's textures and the particle sprites must finish decoding before GIF export starts.

## Existing Minecraft and resource-pack assets

The preview reuses Studio's version-matched vanilla asset acquisition and cache. It does not
download a second client JAR for this feature. Particle definition JSON and referenced PNGs
are captured from those assets, with an optional explicitly selected pack layered over vanilla.

Particle-definition sprite sequences are animated. Missing sprites and particles requiring
special client renderers, such as certain block/item effects, are listed as omissions. PNG
atlas `.mcmeta` animation is not currently simulated. Particle motion, lifetime and fading
are deterministic approximations; Minecraft collision, lighting and all client-specific
particle behaviors are not reproduced.

Captured sprites remain attached to the recording and exported Scenario Lab snapshot.
Replaying a saved capture uses those bytes. **Refresh particle sprites** explicitly captures
the current assets again; changing a resource pack does not rewrite an old recording.

## Image masks and captured inputs

`@imagemap` reads an immutable snapshot of masks already preloaded beneath
`plugins/StarScript/images/`. After adding images, run `/ss reload` and wait for
**Image patterns ready**, then capture sources again. Preview does not read an image file
on every frame. Relative filenames are case-sensitive, matching the runtime cache.

Literal image references are captured with the source. A dynamic filename needs a matching
mask in the captured inputs; unavailable masks are reported. Threshold, inversion, alpha
exclusion and deterministic point sampling match the runtime image loader.

The recording retains its source snapshot, suite, masks, targeter limits and sprite bytes.
Changing inputs leaves the displayed recording intact until another preview is requested.
Cancellation, workspace changes and disposal reject late results. The Scenario Lab handoff
opens an editable draft and does not automatically run it.

## Budgets

| Budget | Limit |
| --- | --- |
| Observation duration in the quick preview | 1–1,200 ticks |
| Recorded particle emitters | 2,048 |
| Total particle samples across the visual timeline | 48,000 |
| Visible particles at one tick | 8,192 |
| Locations per emitter | 8,192, further constrained by captured targeter settings |
| Captured particle types / sprite textures | 64 / 128 |
| Sprite pixels | 2,097,152 |
| Captured image masks | 32, up to 2,097,152 pixels total |
| Combined model, terrain, particle and image preview assets | 8 MiB |

Clipping, invalid input and preview parameter clamps are reported. Native particle `amount`
can multiply a mapped location count; use `amount=1` with zero spread/speed for clear outlines.
Main targeter limits are captured from the server when sources are captured. A saved snapshot
keeps those limits for replay. These preview budgets do not change live combat or particle delivery.

## Examples

Download the [example skill file](examples/particle-skill-preview.yml), also bundled as `examples/particle-skill-preview.yml` in the JAR. Copy it into a MythicMobs
`Skills` folder or use its skill definitions in an editor draft. The image example uses the
sample mask from `examples/images/sigil-mask.png`; copy that PNG to
`plugins/StarScript/images/examples/` before refreshing the image cache.

See [Geometry targeter](Skills-Targeters-geometry) and [image mapping](Skills-Targeters-imagemap) for the full mapping attributes.
