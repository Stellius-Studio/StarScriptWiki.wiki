# Geometry targeter

## Description

Available in **StarScript 1.1.5.0 and newer, Free and Premium**.

`@geometry` returns sampled locations for sixteen named patterns. Use it with MythicMobs'
native particle mechanic to draw a shape, or with another mechanic that accepts locations.
StarScript maps the points; MythicMobs controls particles, color/data, audience and delivery.
No EffectLib, PacketEvents dependency or custom MythicMobs renderer is required by this targeter.

The built-in MythicMobs atom, DNA, helix, wave and equation effects remain available. This
targeter provides a shared set of named location mappings and placement options.

## Examples and shapes

```yaml
ExampleAtom:
  Skills:
  - particles{particle=end_rod;amount=1;hS=0;vS=0;speed=0;y=0} @geometry{shape=atom;rings=3;rad=6;points=192;oy=2}
```

Use `amount=1` and zero spread/speed to preserve the sampled outline. Native particle defaults can turn each sample into a cloud.

## Shapes

| Shape | Main options and result |
| --- | --- |
| `atom` | `rings=3`: intersecting orbital circles in three dimensions |
| `torus` | `tube`: sampled torus surface |
| `torusknot` | `p=2;q=3;tube=1`: closed winding around a torus |
| `helix` | `turns=3;strands=1;height=6`: constant-radius helical paths |
| `dna` | `strands=2;rungs=12`: helical strands with optional connecting rungs |
| `spiral` | `turns=3`: planar spiral from center to outer radius |
| `vortex` | `turns=3;height=6`: tapering helical paths |
| `heart` | Vertical heart outline, sized by radius and height |
| `rose` | `petals=5`: planar lobed rose |
| `spirograph` | `petals=5;ratio=0.5`: closed hypotrochoid-style outline |
| `lissajous` | `fx=3;fy=2;fz=5`: three-dimensional sine path |
| `butterfly` | Vertical butterfly outline |
| `star` | `petals=5;ratio=0.5`: straight alternating inner/outer perimeter |
| `polygon` | `petals=6`: regular polygon perimeter |
| `lemniscate` | Planar figure-eight |
| `wave` | `turns=3;height=2`: sine path along the local forward axis |

Aliases: `knot` = `torusknot`, `doublehelix` = `dna`, `figure8` / `figureeight` = `lemniscate`. Shape names ignore case, hyphens and underscores.

## Attributes

| Input | Default | Meaning |
| --- | --- | --- |
| `shape` | `atom` | Pattern name |
| `points` / `samples` | `192` | Requested samples for each selected center, within the shared cast cap |
| `radius` / `rad` / `r` | `3` | Base radius before scaling |
| `height` / `h` | Twice radius | Vertical dimension; the configured height cap also applies to the derived default |
| `tube` / `tuberadius` | Quarter radius | Minor radius for torus/knot |
| `turns` | `3` | Helix/spiral/vortex/wave winding; negative values reverse winding |
| `rings` | `3` | Atom orbit count |
| `strands` | Helix/vortex `1`, DNA `2` | Helical path count |
| `rungs` | `0` | DNA chords between its first two strands |
| `petals` | `5` | Rose/spirograph lobes, star tips or polygon vertices |
| `p` / `knotp`, `q` / `knotq` | `2`, `3` | Torus-knot winding numbers; `p` is not a points alias |
| `ratio` | `0.5` | Star inner radius or spirograph pen reach |
| `fx`, `fy`, `fz` | `3`, `2`, `5` | Lissajous frequencies; aliases `frequencyx/y/z` |
| `phase` | `0` degrees | Pattern phase; numeric placeholders are evaluated for each cast |

Shape component counts and Lissajous frequencies are integral and bounded to 128. Turns are bounded to -128..128. Invalid dynamic inputs produce no locations and a bounded diagnostic. A pattern is one snapshot: use existing MM repeats, auras or skills to change phase over time. The targeter creates no animation task.

Valid integer ranges are `rings`, `strands`, `p`, `q`, `fx`, `fy` and `fz` from 1 to 128,
and `rungs` from 0 to 128. `petals` is 1..128 for roses, at least 2 for spirographs and
at least 3 for stars/polygons. Star `ratio` is 0..1; spirograph `ratio` is 0..8.
DNA rungs need at least two strands. Radius, height and tube may be zero; radius and tube
each obey `MaxRadius`, while height obeys `MaxHeight`. `turns` can be fractional within -128..128.

## Placement and limits

Both pattern targeters support shared centers, offsets, rotation, scale and relative caster
orientation. See [Pattern placement and limits](Skills-Targeters-patternplacement) for the
full shared attributes, native filtering and `Targeters.Geometry` configuration.

## Aliases

Targeter names: `@geometry`, `@ssgeometry`.

Shape aliases are listed above. `p` configures knot winding; use `points` or `samples`
for the sample count.

## See Also

- [Image map targeter](Skills-Targeters-imagemap)
- [Pattern placement and limits](Skills-Targeters-patternplacement)
- [Targeters](Skills-Targeters)
- [Free and Premium](Free-and-Premium)
