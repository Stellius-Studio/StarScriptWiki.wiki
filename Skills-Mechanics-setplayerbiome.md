## Description
Changes the appearance of already-sent chunks for one player using PacketEvents. Choose a
registered biome with `biome=`, or a custom visual profile with `profile=`. The world biome
and other players remain unchanged. Use [changebiome](Skills-Mechanics-changebiome) for a real
world change.

Available on Paper and Spigot with a compatible PacketEvents plugin. After editing visual
profile definitions and running `/ss reload`, Paper can use
[refreshbiomeprofiles](Skills-Mechanics-refreshbiomeprofiles); Spigot players must reconnect.
Changing to a profile already sent to the player needs neither. See [Paper and Spigot](Paper-and-Spigot#biomes-and-packetevents).

```yaml
EnchantedVision:
  Skills:
  - setplayerbiome{profile=enchanted;radius=3} @trigger
```

Profiles can control fog, sky, water, underwater fog, grass, foliage and dry foliage colors.
They also support fog distances on Minecraft 1.21.11 and the supported 26.x releases, including
26.1, 26.1.1, 26.1.2, 26.2 and 26.3. Use PacketEvents 2.14.0 for 26.3; older supported
servers can use PacketEvents 2.13.0 or a compatible newer release.
Custom profiles require the client and server to use the same protocol version; translated
connections do not receive custom profiles.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| biome | | Registry key such as `minecraft:plains`, `desert`, or a datapack biome sent to this client. Required unless `profile` is supplied. | none |
| profile | | Name under `Profiles` in `biome-effects.yml`, such as `enchanted`. Also accepts `starscript:enchanted`. Takes precedence over `biome`. Supports placeholders. | none |
| radius | r | Square radius in chunks around the player. `0` paints only the current chunk. Only chunks already sent to the player are included. | `0` |

The full height of each selected chunk is painted. The effect is a one-time packet update:
new chunks are not automatically painted, and a server resend or chunk reload replaces the
illusion. Repeat the mechanic if your script needs to maintain the effect.

## Visual profiles

Edit `plugins/StarScript/biome-effects.yml`. A starter `enchanted` profile is created when
StarScript first starts. Colors accept quoted `'#RRGGBB'`, quoted `'0xRRGGBB'`, or decimal
RGB integers from 0 to 16777215. Quote hex colors so YAML does not treat `#` as a comment.

```yaml
Profiles:
  enchanted:
    base: minecraft:plains
    fog-color: '#8866AA'
    sky-color: '#9988DD'
    water-color: '#4477CC'
    water-fog-color: '#223366'
    grass-color: '#55AA88'
    foliage-color: '#66BB99'
    dry-foliage-color: '#AA9977'
    grass-color-modifier: none
    fog-start-distance: 0
    fog-end-distance: 96
```

Omitted settings come from `base`. Bases can be vanilla or server datapack biomes; profiles
cannot inherit from other profiles. Profile names use lowercase letters, digits, `_`, `-`
and `/`. Selecting `profile=enchanted` is equivalent to `biome=starscript:enchanted`.

At server startup, this same profile also registers the real biome `enchanted:plains` for
[setbiome](Skills-Mechanics-setbiome). `starscript:enchanted` remains the separate client
profile key, allowing online visual edits without changing the registered world definition.
Real world definition changes take effect after a server restart.

| Setting | Meaning |
|---------|---------|
| `fog-color` | Atmospheric fog tint |
| `sky-color` | Sky tint |
| `water-color` | Water surface tint |
| `water-fog-color` | Underwater fog tint |
| `grass-color` | Grass tint |
| `foliage-color` | Biome-tinted foliage color; some blocks have fixed colors |
| `dry-foliage-color` | Dry foliage tint |
| `grass-color-modifier` | `none`, `swamp`, or `dark_forest`; supplying `grass-color` defaults this to `none` |
| `fog-start-distance`, `fog-end-distance` | Atmospheric fog distances in blocks |
| `sky-fog-end-distance`, `cloud-fog-end-distance` | Sky and cloud fog end distances |
| `water-fog-start-distance`, `water-fog-end-distance` | Underwater fog distances |

Client biome blending, weather, dimension settings, resource packs and graphics settings can
influence the final appearance. These profiles change biome visuals; they do not change real
weather, terrain, spawning or server-side biome conditions.

Run `/ss reload` after editing. On Paper, use
[refreshbiomeprofiles](Skills-Mechanics-refreshbiomeprofiles) for the player, or reconnect, to
receive new or changed definitions. The refresh briefly reloads the world view. On Spigot,
players must reconnect to receive those definitions. Switching between profiles already sent
to a player is immediate and needs no refresh or resource pack on either platform.
Invalid configuration keeps the last successfully loaded profiles and reports the error.

Custom client definitions share the server biome registry's existing palette capacity.
The available space depends on the number of registered biomes, including real profile
biomes and datapack biomes. Profiles that do not fit are logged and unavailable on that
connection, rather than changing how existing chunk palettes are encoded.

## Restore the normal view

On Paper, a successful registry refresh reloads the world view with its actual biome layout,
including mixed biomes and vertical differences:

```yaml
RestoreNormalView:
  Skills:
  - refreshbiomeprofiles @trigger
```

On Spigot, reconnect or resend the affected chunks to restore their real biome layout. A
reconnect is required to receive changed profile definitions.

Repainting with `biome=plains` paints the entire selected area as plains; it does not restore
a mixed original layout.

## See Also

- [Biome Visual Profiles: setup and online edits](Examples-BiomeProfiles)
- [changebiome](Skills-Mechanics-changebiome)
- [reloadchunks](Skills-Mechanics-reloadchunks)

A chunk reload only refreshes the biome IDs in chunk data. It cannot update the custom
color and fog definitions stored in the client registry.
