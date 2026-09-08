## Description
Fires when the player's client reports that it has finished loading terrain and is
ready to be shown things, driven by the real vanilla serverbound `minecraft:player_loaded`
packet (added in Minecraft 1.21.4), via PacketEvents.

This can fire again after [refreshbiomeprofiles](Skills-Mechanics-refreshbiomeprofiles)
returns the player to the world. Use it to reapply a biome visual after loading. Do not start
a registry refresh unconditionally here, because each refresh can cause another ready event.

Unlike [`~onJoin`](Skills-Triggers-join) (`PlayerJoinEvent`), which fires while the client is
still on the loading/downloading-terrain screen, this is a genuine "ready" signal straight from
the client itself, with no guessing at a `delay=` tick count to avoid messages/effects landing too
early or getting missed.

Requires PacketEvents installed. The token still parses fine in scripts without it, but reports
an error and never actually fires; see PacketEvents' own install docs if you don't have it.

If the script already needs `~onJoin`'s config/variables (`firstjoin=`, `event-message`, ...),
`~onJoin{ready=true}`/`~onFirstJoin{ready=true}` wait for this same signal without needing a
second trigger binding: see [Universal trigger token options](Skills-Scripts#universal-trigger-token-options).


## Config
No config.


## Skill Variables
None.


## Examples
```yaml
Skills:
- message{m="<green>Welcome, <trigger.name>!"} @self ~onPlayerReady
- sethealthscale{scale=20} @self ~onPlayerReady
```

```yaml
# No more guessing a delay=, the client is genuinely ready the moment this fires.
Skills:
- setmaxhealth{amount=200} @self ~onPlayerReady
- setHealth{amount=200} @self ~onPlayerReady
- sethealthscale{scale=20} @self ~onPlayerReady
```


## See Also
- [`~onJoin`](Skills-Triggers-join): fires earlier, before the client has actually loaded in; use this trigger instead for anything the player needs to visually see correctly right away.
- [`sethealthscale`](Skills-Mechanics-sethealthscale): a common pairing, since a health-bar scale set too early can render incorrectly until the client catches up.
