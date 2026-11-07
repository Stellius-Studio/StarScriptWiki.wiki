# Studio creators

StarScript Premium 1.1.7.0 adds four creators to Studio: MOTDs, player heads,
banners and display entities. Open **MOTD creator** or **Display wizard** from
the Editor toolbar, and **Head creator** or **Banner creator** from Textures.
The server's feature switches and your connection permissions control which
tools appear.

MOTD and display creators apply changes to the current editor draft. Review the
generated YAML, save it and reload its owning plugin when ready. Copying or
exporting YAML creates a local copy; opening a creator does not cast a skill or
spawn an entity.

Head and banner creators use **Save Texture** before **Export Item**. Saving
writes the design to the server. Export opens an unsaved item YAML draft that
you can review, save in the appropriate item folder and reload separately.

## MOTD creator

Open a skill or script draft, then choose a skill list and either append a
`setmotd` line or update an existing one. Edit the two message lines and use
the formatting buttons on a text selection for colors, gradients, bold, italic
or underline. The result is StarScript's native `setmotd{text=...}` mechanic.

The wizard escapes Mythic's special characters and line breaks when composing
the expression. Updating an existing line keeps its other arguments and
surrounding skill content. A new reusable skill still needs your chosen
trigger or a call from another skill before it runs.

```yaml
ServerMotd:
  Skills:
  - setmotd{text="<gold>My Server<&nl><gray>Welcome back"}
```

Expand **Preview font assets** to load the versioned vanilla fonts and an
optional server resource pack. Pack fonts and glyphs become available for
insertion. Pixel shifting requires matching space-font glyphs in the loaded
pack. The preview supports ordinary text formatting and gradients; runtime
placeholders and advanced MiniMessage behavior resolve on the server or client.

**Apply to draft** requires the document captured by the wizard to remain
current. If you edit or switch the source, use **Load current draft** before
applying. The creator accepts two lines, up to 2,048 characters in total.

## Head creator

Load a head from a Mojang texture URL, texture hash, skin-property base64,
player UUID or `hdb:<id>`. If HeadDatabase is installed and available, search
its catalog, page through results and choose an entry. HeadDB is optional;
official Mojang inputs remain available when it is absent. Head requests fetch
only supported Mojang skin sources.

The head preview uses the Minecraft skin atlas, including the outer head
layer. Local PNG imports accept a 64×64 skin or a legacy 64×32 skin, at most
1 MiB. Use **Edit pixels in image editor** to send the atlas to the existing
texture editor. Apply those edits back to the creator when finished.

An unchanged resolved Mojang skin exports native Mythic item data:

```yaml
my_head:
  Id: PLAYER_HEAD
  Display: My head
  Options:
    SkinTexture: '<resolved skin-property base64>'
```

Imported PNGs and pixel-edited heads require **MythicCrucible's resource-pack
item/model pipeline**. Saving publishes a custom model and texture; the exported
item refers to that saved model. Editing pixels does not upload a new signed
Mojang skin property. Build and distribute the resulting Crucible resource pack
through your normal pack workflow so clients can see it.

## Banner creator

Choose one of the 16 dye colors for the base, then add colored pattern layers.
Use **Up**, **Down** and **Remove** to change their order; Undo and Redo retain
up to 64 design states. The creator supports up to 16 layers and paints them
in list order using the loaded Minecraft banner masks. A pattern whose texture
is missing from the selected Minecraft version or pack is reported in the UI.

An unedited pattern design exports native Mythic banner data:

```yaml
my_banner:
  Id: WHITE_BANNER
  Display: My banner
  BannerLayers:
  - RED minecraft:stripe_bottom
  - BLACK minecraft:border
```

**Edit pixels in image editor** opens the composed 20×40 cloth image. Free pixel
edits require a Crucible custom model, as with edited heads. Changing pattern
layers or restoring a pattern-history state returns the design to its native
layer representation and replaces free pixel edits.

For both appearance creators, **Export Item** is enabled only after saving the
current design revision. Changing the name, skin, layers or pixels requires
another save. A save that finishes after the design changes does not authorize
export of the newer revision. The normal native head/banner forms retain their
native metadata; a custom pixel design uses the exact custom item returned by
the resource-pack save.

## Display wizard

Open a mob YAML draft and choose an existing display mob, or **New display mob**.
The wizard supports MythicMobs' native `block_display`, `item_display` and
`text_display` types with their `DisplayOptions` mapping. Applying merges the
changed fields into the draft, retaining other mob fields, skill lists,
unrecognized options, sibling definitions and comments. Editing shared YAML
alias mappings is rejected to avoid changing their other users.

Load vanilla preview assets or select an available server resource pack. Block
and item previews use their actual captured Minecraft models and textures.
Text uses the shared font renderer. Missing/provider-defined models, dynamic
placeholders and unsupported item-model branches are reported rather than
replaced with an invented cube.

### Move displays directly in the preview

Choose **Move**, **Rotate** or **Scale** above the canvas, then drag a colored
axis handle. The red, green and blue axes represent X, Y and Z. Drag elsewhere
to orbit and scroll to zoom. Orbit and zoom pause while a transform handle is
being dragged, keeping the placement stable.

In Rotate mode, choose **Left · after scale** or **Right · before scale**.
Editing one rotation preserves the other native field. The right rotation is
applied to the local geometry before scaling; its rings are orientation guides,
so rotating it under nonuniform or mirrored scale need not produce a rigid
rotation in world space. Existing Euler fields stay in degrees; quaternion
fields keep their four-value form.

**Snap increments** is optional and starts off. Move/grid step defaults to
0.25 blocks, rotation to 15 degrees and scale to 0.1. Movement and scale snap
relative to the placement at the start of each drag, retaining off-grid values
without an initial jump. The ground-grid spacing follows the move step. Scale
handles multiply the captured signed axes and preserve mirrors. A zero scale
axis stays collapsed during a handle drag; restore it with keys or its numeric
field.

Focus the canvas to nudge the selected mode: Left/Right change X, Up/Down change
Y, and PageUp/PageDown change Z. Hold Shift for one tenth of the configured step.
For rotation, these keys turn the selected native rotation around its local
axes. Scale nudges add or subtract the scale step, including through zero.

Numeric fields update while dragging. The YAML proposal updates shortly after
movement settles; Apply, Copy and Export wait until it reflects the current
placement. **Reset transform** restores Translation to zero, Scale to one and
both rotations to identity. **Reset camera** restores the viewing angle and
frames the display without changing YAML; **Fit display** keeps your angle.

```yaml
StudioDisplay:
  Type: block_display
  DisplayOptions:
    Block: oak_log[axis=x]
    Translation: '0,1,0'
    Scale: '1,1,1'
    LeftRotation: '0,45,0'
    RightRotation: '0,0,0,1'
    Billboard: FIXED
    BlockLight: -1
    SkyLight: -1
    Width: 0
    Height: 0
```

| Common field | Meaning |
| --- | --- |
| `Translation`, `Scale` | Three comma-separated x,y,z values. Use Scale to change visual size. |
| `LeftRotation`, `RightRotation` | Three values are Euler **degrees**; four are quaternion x,y,z,w. The native transform order is translation × left rotation × scale × right rotation. |
| `Billboard` | `FIXED`, `CENTER`, `HORIZONTAL` or `VERTICAL`. |
| `BlockLight`, `SkyLight` | Each accepts -1 or 0..15. Set **both to -1** for ambient lighting. The inspected Mythic source defaults to 15/15 and applies a mixed override if either value is nonnegative, clamping its negative peer to 0. |
| `ViewRange` | Client visibility-distance multiplier. |
| `Width`, `Height` | Culling bounds, independent of the visual transform. A zero value disables the display culling box. The cyan preview wireframe shows these bounds. |
| `ShadowRadius`, `ShadowStrength` | Entity ground-shadow settings. Browser shadows are approximate. |
| `ColorOverride` | Glow color as a signed 32-bit ARGB integer or comma-separated a,r,g,b channels, each 0..255. Enable the border with `Options.Glowing: true`; the wizard's glow checkbox writes that separate option. |
| `TeleportDuration` | 0..59 ticks; applied by the native provider on Minecraft 1.20.2 and newer. |
| `InterpolationDelay`, `InterpolationDuration` | Native interpolation timing values in ticks. The preview shows the authored pose; it does not simulate server teleports or interpolation. |

| Type | Additional native fields |
| --- | --- |
| `block_display` | `Block`: material and optional block state, for example `bell[facing=north]`. |
| `item_display` | `Item`: material or Mythic item reference. `Transform`: `NONE`, `THIRDPERSON_LEFTHAND`, `THIRDPERSON_RIGHTHAND`, `FIRSTPERSON_LEFTHAND`, `FIRSTPERSON_RIGHTHAND`, `HEAD`, `GUI`, `GROUND` or `FIXED`. Static captured custom-model-data branches are supported; runtime predicates and provider-only models may require in-game review. |
| `text_display` | `Text`, `Opacity` (0..255), `DefaultBackground`, `BackgroundColor` (ARGB), `LineWidth`, `Alignment` (`CENTER`/`LEFT`/`RIGHT`), `Shadowed`, `SeeThrough`. |

Native schema details are described in MythicMobs'
[DisplayOptions documentation](https://wiki.mythiccraft.io/mythicmobs/Mobs/DisplayOptions).
The wizard uses the inspected provider source for Euler units and the paired
lighting behavior above. Paper resolves display text through MiniMessage;
platform and Minecraft-version behavior can differ. The browser preview is a
local authoring aid: billboards, lighting, shadows, line wrapping and text
occlusion are approximations, and runtime placeholders are not evaluated.

The display creator accepts YAML up to 2 MiB and 512 top-level definitions.
Text is limited to 4,096 characters; text previews are bounded to 64 lines and
1,024-pixel dimensions. Large transforms and non-unit quaternions may be retained
in YAML while the preview reports that it cannot render them faithfully.

## Server feature switches

Configure `LocalEditor.Features` in StarScript's `config.yml`. All switches
default to `true`. Restart after changing them. They restrict Studio tools and
their related routes, including external panels using the same API; they do
not grant permissions, change the edition or disable script runtime features.
Shared asset routes remain available when another enabled tool needs them.
The bundled Studio panel still requires Premium and `LocalEditor.Enabled`.

```yaml
LocalEditor:
  Features:
    Editor: true
    VisualGraph: true
    TextureEditor: true
    AnimationPreview: true
    ParticlePreview: true
    GuiEditor: true
    ItemEditor: true
    FontEditor: true
    MotdWizard: true
    HeadCreator: true
    BannerCreator: true
    DisplayWizard: true
    ScenarioLab: true
    Profiler: true
    LiveDebug: true
    Workflows: true
    PacketCapture: true
    PluginPanels: true
  Windows:
    Disabled:
    - animation-tools.gif
    - debug-windows.values
```

| Switch | Tool |
| --- | --- |
| `Editor` | Main YAML editor. |
| `VisualGraph` | Script and workflow graphs; the existing `LocalEditor.VisualGraphs` setting also applies. |
| `TextureEditor` | Texture canvas, model/UV editing and texture operations. |
| `AnimationPreview`, `ParticlePreview` | Model animation and captured particle-skill preview respectively. |
| `GuiEditor`, `ItemEditor`, `FontEditor` | Functional GUI, item definition and font tools respectively. |
| `MotdWizard`, `HeadCreator`, `BannerCreator`, `DisplayWizard` | The four creators described above. |
| `ScenarioLab` | Simulation reports and live observation tools. |
| `Profiler`, `LiveDebug`, `Workflows`, `PacketCapture`, `PluginPanels` | Their respective diagnostics, workflow and plugin-panel tools. |

Disabled tools are not mounted or background-polled by Studio. Large tools load
when first opened; disconnecting invalidates pending workspace actions. Asset
previews reuse Studio's existing versioned Minecraft assets and server pack
sources. `LocalEditor.VanillaAssets.Download` and `ClientJar` continue to control
how vanilla preview assets are obtained.

## Server-disabled windows

`LocalEditor.Windows.Disabled` takes stable, case-sensitive `group.window` IDs,
with at most 256 entries. These are whole workspace windows rather than
individual form controls. Server-disabled windows cannot be restored using
the browser's Layout preferences. Disabling a tool's required main window also
removes that tool's capability; disabling an accessory window only removes
that window. Use the feature switches for whole creators.

| Group | Window IDs (append to the group with a dot) |
| --- | --- |
| `editor-shell` | `files`, `editor` |
| `editor-validation` | `validation` |
| `editor-accessories` | `font` |
| `texture-shell` | `library`, `canvas`, `settings` |
| `texture-settings` | `colour`, `layers`, `selection`, `template`, `model`, `animation`, `export` |
| `texture-preview` | `preview` |
| `texture-frames` | `frames` |
| `scenario-flow` | `source`, `scene`, `run` |
| `animation-preview` | `preview` |
| `animation-tools` | `camera`, `gif`, `library`, `mobs` |
| `gui` | `preview`, `regions` |
| `gui-font` | `font` |
| `definition-preview` | `fields`, `yaml` |
| `definition-item` | `appearance` |
| `scenario-tools` | `advanced`, `history`, `files` |
| `scenario-results` | `results` |
| `scenario-live` | `observation` |
| `debug-windows` | `condensed`, `execution`, `casters`, `targets`, `conditions`, `values` |
| `workflows` | `runs`, `detail` |
| `profiler` | `summary`, `insight`, `timeline`, `results` |
| `script-graph` | `catalog`, `canvas`, `inspector` |
| `workflow-graph` | `catalog`, `canvas`, `inspector` |

For example, `texture-settings.export` hides the texture export window, while
`TextureEditor: false` restricts the texture tool itself. A window layout is
not a replacement for the Editor API's credential scopes and write settings.

See [Web Editor](Web-Editor) for general editing and layout controls and the
[Editor API](Editor-API) for connection and scope requirements.
