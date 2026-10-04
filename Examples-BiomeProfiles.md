## Give a player custom biome colors

This example gives players purple fog and blue water without changing the world's real biome.
It uses PacketEvents and a client running the same protocol version as the server. See
[setplayerbiome](Skills-Mechanics-setplayerbiome) for supported versions and all settings.

### 1. Define the appearance

Edit `plugins/StarScript/biome-effects.yml`. StarScript creates this file at startup.
Keep any other profiles you already use.

```yaml
Profiles:
  enchanted:
    base: minecraft:plains
    fog-color: '#8159aa'
    sky-color: '#9988DD'
    water-color: '#4477CC'
    water-fog-color: '#223366'
    grass-color: '#55AA88'
    foliage-color: '#66BB99'
    fog-start-distance: 0
    fog-end-distance: 96
```

Quote hex colors so YAML treats them as values. Omitted settings come from the base biome.

### 2. Apply the profile after terrain loads

Save this as `plugins/StarScript/scripts/biome-visuals.yml`:

```yaml
EnchantedOnReady:
  Skills:
  - setplayerbiome{profile=enchanted;radius=3} @self ~onPlayerReady

RefreshVisualProfiles:
  Skills:
  - refreshbiomeprofiles @trigger
```

Run `/ss reload`, then connect. The first script paints the chunks already sent to each
player within three chunks of their position. This is a one-time update: moving into new
chunks does not automatically paint them, and a server chunk resend replaces the effect.

This example applies the profile to every player who becomes ready. For selective effects,
call `setplayerbiome` from your own script with the desired player target instead.

### 3. Send edits to an online player

The online refresh below is for **Paper**. On **Spigot**, run `/ss reload`, then reconnect the
player so the new definitions are sent during login. `EnchantedOnReady` can apply the profile
after reconnecting. Spigot cannot perform `refreshbiomeprofiles` without a disconnect.
See [Paper and Spigot](Paper-and-Spigot#biomes-and-packetevents).

Change a color in `biome-effects.yml`, then run:

```text
/ss reload
/ss test RefreshVisualProfiles Alex
```

Replace `Alex` with the online player's name. The refresh briefly reloads that player's
world view and sends the updated profile definitions. `EnchantedOnReady` reapplies the
profile when their client finishes loading. Other connected players retain their previous
definitions until they refresh or reconnect.

The refresh starts asynchronously. Putting `setplayerbiome` immediately after
`refreshbiomeprofiles` in the same skill does not wait for loading to finish. Do not put the
refresh itself on `~onJoin` or `~onPlayerReady` without a guard against repeated refreshes.

If a refresh is rejected, check the server log. Other plugins' legacy `PlayerLoginEvent`
listeners can block Paper reconfiguration; the log names them. A missing registry snapshot
or a connection that already used the legacy login path requires a reconnect after the
underlying issue is resolved. See [refreshbiomeprofiles](Skills-Mechanics-refreshbiomeprofiles).

## Change the real world with the same profile

The `enchanted` profile with `base: minecraft:plains` also registers a real biome named
`enchanted:plains`. Restart the server after creating or editing its world definition, then use:

```yaml
EnchantTheWorld:
  Skills:
  - setbiome{biome=enchanted:plains;radius=32} @selfLocation
```

This changes the saved world biome for everyone. It needs neither a datapack nor PacketEvents.
Here `radius` is in blocks; `setplayerbiome` uses chunks. The change persists across restarts.
Add `duration=6000` for a temporary change lasting five minutes.

For an export that supports server upgrades, enable the [optional biome datapack](Biomes-Datapack).
Its configurable version overlays work alongside the existing startup registration.

`/ss reload` and player registry refreshes still update the separate client visual profile;
the real world definition waits for a restart. Keep `data/world-biome-profiles.json` with
your backups so removed or renamed profiles remain available to saved chunks. See
[setbiome](Skills-Mechanics-setbiome) for the complete world-biome workflow.

### Chunk reloads and normal biomes

`reloadchunks` operates on server chunks. It cannot send new color or fog definitions to a
client. Use a registry refresh after editing profiles; switching between profiles the player
already received only needs `setplayerbiome`.

To restore the normal biome layout, stop any script that reapplies the visual, run `/ss reload`
if you edited scripts, and refresh the player. The example's `EnchantedOnReady` would otherwise
paint the profile again when loading finishes.

### Choosing the connection trigger

`~onConnect` runs during initial configuration with profile identity variables and no player
entity. Use `~onJoin` or `~onPlayerReady` for player-targeted actions. Initial configuration
does not repeat during this refresh. See [~onConnect](Skills-Triggers-connect) for migration
examples and the available variables.
