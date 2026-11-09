# Model Studio

Model Studio is Premium Studio's editor for Model Engine `.bbmodel` blueprints. Build
and pose a model, paint its textures, set which textures glow, and preview the result
without leaving the browser. Open **Textures**, then **Model studio**.

It opens with a start card: keep the blank model, import a `.bbmodel` file, or pick a
model saved on the server. The card closes as soon as you choose or start editing. The
header shows the model's name and whether it has unsaved changes.

| Workspace | Use it to |
|-----------|-----------|
| **Edit** | Move, rotate and resize bones and cubes, and set UVs. |
| **Paint** | Paint textures straight onto the model. |
| **Animate** | Pose bones and set keyframes. |
| **Item display** | Preview and adjust Java item display slots. |

**Save** writes the model to the selected source and also works on a brand-new model,
creating its blueprint there. When saving is unavailable, hover **Save** to see why.
Saving does not reload Model Engine; reload it afterward to regenerate its pack.
**File → Export .bbmodel** downloads a copy instead.

## Make a texture glow

Each texture has a render mode, the same setting as Blockbench's **Render Mode**:

| Render mode | Result |
|-------------|--------|
| **Default** | Lit like the rest of the model. |
| **Emissive** | Every face using the texture glows at full light, day or night. |
| **Additive** | Kept for Blockbench projects. **Checks** warns that Model Engine may not draw it. |

Right-click a texture in the **Textures** list, or use the sun button on its row, and
choose **Render mode → Emissive**. The mode is saved in the `.bbmodel` as
`render_mode`, so Blockbench and Model Engine read the same value. Glow applies to the
whole texture: put the glowing parts of a model on their own texture.

Model Engine chooses how emissive textures look in game with
`Model-Generator.Emissive-Mode` in its own configuration:

| `Emissive-Mode` | In game |
|-----------------|---------|
| `VANILLA` (default) | Glowing faces keep Minecraft's face shading. |
| `FULLBRIGHT` | Glowing faces are flat and fully lit, like the Blockbench preview. Needs `Create-Shader: true` and a 1.21.6 or newer client; 1.21.2 to 1.21.5 clients still see the Vanilla look. |

**View → Emissive textures** switches the preview between **Vanilla** and
**Fullbright** so you can check the look your server uses. **View → Night lighting**
dims the studio lights so glowing faces stand out. Both are preferences for this
browser, shared with the [animation preview](Scenario-Lab#animated-model-and-camera-views).
They are not stored in the model and do not read or change the server's setting.

With `FULLBRIGHT`, Model Engine writes emissive textures at alpha 254 and draws any
item-texture pixel at exactly that alpha unlit. **Checks** warns when a texture that
is not emissive contains such pixels, since they would glow by accident. Repaint them
at full opacity, or at 253 and below.

The preview is an approximation. Emissive parts do not light nearby blocks, and bloom
and dynamic lights are not rendered. A Model Engine build without emissive texture
support ignores the render mode. Check the result in game before release.

## Preview and export

**Preview in game scene** shows the model you are editing, unsaved changes included,
with the animation selected in the timeline. **Back to Model Studio** returns, and
pressing Preview again picks up later edits.

**File → Export Java block/item model** writes a vanilla model JSON. Cubes that use an
emissive texture get `light_emission: 15`, and the export lists them.

## Keyboard and painting

**Help → Keyboard shortcuts** lists every shortcut. The most used:

| Key | Action |
|-----|--------|
| Q, V, R, S, P | Select, Move, Rotate, Resize and Pivot tools. |
| N | Add a cube. |
| Ctrl+D | Duplicate the selection. |
| Delete | Remove the selection. In **Animate** it removes the selected keyframe, never the bone. |
| F2 | Rename the selected outliner row. |
| F, Home | Frame the model, reset the camera. |
| Ctrl+Z, Ctrl+Shift+Z | Undo, redo. |
| Ctrl+S | Save. |

The outliner, menus and timeline keyframes work from the keyboard: arrow keys move,
Enter selects, and Left/Right nudge a selected keyframe.

The paint tools match the texture editor: **Pencil**, **Erase**, **Fill** and **Pick**
on B, E, G and I, brush sizes from 1 to 32 px with [ and ], and opacity from 0 to 255.
**File → Paint saved model in Texture editor…** opens the full texture editor; **Edit
model in Model studio** in its toolbar brings the model back with its painted texture.

## See also

- [Scenario Lab](Scenario-Lab#animated-model-and-camera-views): animation preview, cameras and GIF export.
- [Studio Creators](Studio-Creators): heads, banners and display entities.
- [Web Editor](Web-Editor): enable and open Studio.
