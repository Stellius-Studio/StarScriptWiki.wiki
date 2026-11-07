# Black and white image targeter

## Description

Available in **StarScript 1.1.5.0 and newer, Free and Premium**.

`@imagemap` turns a local image mask into locations for MythicMobs' native particle mechanic
or another location mechanic. The threshold selects dark or bright pixels; MythicMobs
chooses the particle type and color. No EffectLib, PacketEvents dependency or custom
MythicMobs renderer is required by this targeter.

## Files, attributes and examples

Put static PNG, JPEG or BMP images beneath `plugins/StarScript/images/`, including optional subdirectories. Run `/ss reload` after adding or changing files, and wait for the image-preload completion message. Images preload asynchronously on startup/reload; casts read the immutable cache only.

```yaml
ExampleImage:
  Skills:
  - particles{particle=end_rod;amount=1;hS=0;vS=0;speed=0;y=0} @imagemap{file=examples/sigil-mask.png;width=8;threshold=128;points=1024;plane=xy;oy=4}
```

| Input | Default | Meaning |
| --- | --- | --- |
| `file` / `image` | Required | Relative path beneath StarScript's `images` directory; supports placeholders |
| `width` / `size` | `8` blocks | Canvas width; height follows the source aspect ratio |
| `spacing` / `pixelspacing` | `0` | Positive world-unit distance per source pixel overrides width; zero uses width |
| `threshold` | `128` | Select nontransparent pixels whose luminance is at or below 0..255 |
| `invert` / `inverted` | `false` | Select the complementary nontransparent pixels above the threshold |
| `points` / `samples` | `512` | Maximum selected pixels for each center, within the shared cast cap |
| `plane` | `xy` | `xy` vertical X/Y; `xz` horizontal X/Z; `yz` vertical Y/Z |

Black-on-white images use the default selection. For white-on-black artwork, use `invert=true`. Fully transparent pixels are always excluded. The threshold converts luminance into a binary mask; it does not assign particle colors. MM's particle options choose the color.

Pixel centers are mapped about the image center with aspect ratio preserved. Large masks are deterministically sampled within the point budget. Black/white masks use uniform raster ranks; grayscale threshold selections use stable luminance/raster ranks, with selected points returned in raster order. There is no upsampling to invent extra painted pixels.

The plane is placed in world space, not automatically billboarded to each viewer. Rotation or a negative axis scale can change which side/orientation is presented.

Match the exact relative filename and its case, including on Windows. Supported suffixes
are `.png`, `.jpg`, `.jpeg` and `.bmp`. Adding or editing an image does not start an image-file
watcher; use `/ss reload` to refresh the cache.

## Sample files

The example skill file contains black-foreground and white-foreground variants:

- [Example MythicMobs skills](examples/particle-geometry/particle-geometry.yml)
- [Black sigil on white](examples/particle-geometry/images/sigil-mask.png)
- [White sigil on black](examples/particle-geometry/images/sigil-mask-white.png)

Copy the sample masks into `plugins/StarScript/images/examples/`. Copy the example skill
file into `plugins/MythicMobs/Skills/`. Reload StarScript and wait for `Image patterns ready`,
then reload MythicMobs' skill definitions. The `Geometry_ImageWhite` example uses:

```yaml
ExampleWhiteImage:
  Skills:
  - particles{particle=end_rod;amount=1;hS=0;vS=0;speed=0;y=0} @imagemap{file=examples/sigil-mask-white.png;width=8;threshold=128;invert=true;points=1024;plane=xy;oy=4}
```

Use `amount=1` and zero spread/speed to keep individual pixels distinct. These example
resources are also bundled inside the StarScript JAR; they are not installed automatically.

## Reload and cache

Startup and `/ss reload` preload local image files asynchronously. Wait for the completion
message before casting a newly added image. A cast reads the existing immutable cache;
it does not read/decode a file or schedule a load. Existing targeters see replaced or deleted
files after a successful reload. Concurrent reload requests are coalesced.

File size, image dimensions, pixel counts and total retained pixels are bounded. Assets must
stay beneath `plugins/StarScript/images/`; URLs, absolute paths, traversal and symbolic-link
or junction escapes are rejected. See [Pattern placement and limits](Skills-Targeters-patternplacement)
for `Targeters.ImageMap` defaults, hard ceilings and shared placement attributes.

## Aliases

Targeter names: `@imagemap`, `@ssimagemap`.

## See Also

- [Geometry targeter](Skills-Targeters-geometry)
- [Pattern placement and limits](Skills-Targeters-patternplacement)
- [Targeters](Skills-Targeters)
- [Free and Premium](Free-and-Premium)
