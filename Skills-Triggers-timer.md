## Description
Fires repeatedly on a fixed interval. This is not a Bukkit event — it's driven by StarScript's
own scheduler. By default it has no real player caster (a virtual caster anchored at the first
world's spawn location); with `perplayer=true` it fires once per currently-online player instead,
giving it a real player caster each time. With `perworld=true` it fires once per loaded world
(optionally filtered by `environment=`) instead of once globally, exposing that world's name as
`event-world`. `perworld` and `perplayer` can combine, firing once per online player per matching
world.


## Config
| Attribute   | Description                                                                  | Default |
|--------------|-------------------------------------------------------------------------------------|---------|
| interval     | Ticks between each fire (20 ticks = 1 second). **Required** — the binding is silently skipped with a warning if missing or less than 1 | none    |
| perplayer    | If true, fires once per currently-online player instead of once globally                | false   |
| perworld     | If true, fires once per loaded world (optionally filtered by `environment=`) instead of once globally | false   |
| environment  | Only relevant with `perworld=true` — filters to a `World.Environment` name (`NORMAL`, `NETHER`, `THE_END`) | any world |


## Skill Variables
| Variable       | Description                                                              |
|------------------|-----------------------------------------------------------------------------|
| `event-world`      | The matching world's name. Only present when `perworld=true` and `perplayer=false` |


## Examples
```yaml
Skills:
- broadcast{m="<gray>The server has been up for a while now."} @onlineplayers ~onTimer{interval=72000}
```

```yaml
# perplayer=true gives this a real player caster, firing once per online player every 5 seconds.
Skills:
- actionbar{m="<aqua><trigger.health>/<trigger.maxhealth> HP"} @self ~onTimer{interval=100;perplayer=true}
```

```yaml
# perworld=true fires once per Overworld-type world every 30 seconds, with event-world set.
Skills:
- countplayers{var=count} @targetedLocation ~onTimer{interval=600;perworld=true;environment=NORMAL}
- message{m="<aqua><skill.var.event-world>: <skill.var.count> players online"} @self ~onTimer{interval=600;perworld=true;environment=NORMAL}
```


## See Also
- [serverStart](Skills-Triggers-serverStart) — the other scheduled (non-Bukkit-event) trigger, fires once.
