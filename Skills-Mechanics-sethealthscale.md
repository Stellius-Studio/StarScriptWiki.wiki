## Description
Sets how many hearts a player's client renders their health bar as, independent of their real
(possibly much larger) max health, via the real vanilla/Bukkit `Player#setHealthScaled`/
`Player#setHealthScale` API. This is a genuine, documented Minecraft protocol feature, not a
packet illusion or client spoof: once set, the client automatically renders

```
getHealth() / getMaxHealth() * getHealthScale()
```

hearts on every health change, with no per-damage recompute needed and no PacketEvents dependency.
This is the same technique MythicLib (the shared library behind MMOItems/MMOCore) uses for its
own big-number health-bar scaling.

Works both as `@self` and via a targeter (`@target`, `@PIR`, `@trigger`, etc.), setting it for the
caster, or for any targeted player.


## Config
| Attribute | Description | Default |
|-----------|-------------|---------|
| scale     | Hit points the bar represents, e.g. `20` for a normal-looking 10-heart bar no matter how large the player's real max health is. | `20` |
| enabled   | `false` restores the player's normal 1:1 health display (real health shown directly, uncapped). | `true` |


## Examples
```yaml
# Basic: always show a normal 10-heart bar, applied to the caster.
Skills:
- sethealthscale{scale=20} @self
```

```yaml
# Apply to any targeted player instead of the caster.
Skills:
- sethealthscale{scale=20} @PIR{r=10}
```

```yaml
# Full pattern: give a player a large real max health (MythicMobs' own setmaxhealth),
# but keep a normal-looking 10-heart display. A fresh join is always full health, so
# healing to the new max afterward keeps this correct regardless of setmaxhealth's
# mode= - no dependency on that field at all. ~onPlayerReady (needs PacketEvents) fires
# from the client's own genuine "finished loading" signal, avoiding any delay= guesswork;
# swap in ~onJoin{delay=20} instead if PacketEvents isn't installed.
BigHealthPlayer:
  Skills:
  - setmaxhealth{amount=200} @self ~onPlayerReady
  - setHealth{amount=200} @self ~onPlayerReady
  - sethealthscale{scale=20} @self ~onPlayerReady
```

With the script above, a player's real max health is 200 (10x a normal player), but their client
always shows a plain 10-heart bar - each heart now represents 20 real HP instead of 2. Taking 40
real damage removes exactly 2 of the displayed hearts, since the bar always reflects the
percentage of real health remaining, not an absolute HP count.


## See Also
- MythicMobs' own `setmaxhealth`/`setHealth` mechanics: set the real health values this mechanic's display scale sits on top of.
- [`~onPlayerReady`](Skills-Triggers-playerReady): the recommended trigger for applying this once per session; avoids the `~onJoin` client-loading race entirely (needs PacketEvents).
- [`~onJoin`](Skills-Triggers-join): fallback if PacketEvents isn't installed; use `delay=20` to avoid the same race.
