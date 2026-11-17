## Introduction

`skilltgt` (alias `skilltarget`) continues the rest of a script's `Skills:` list with a new
inherited target. It replaces the usual "hop" where every change of target needs its own
`skill{s=next_step} @NewTargeter` and a separate skill for the lines that follow.

```yaml
Smite:
  Skills:
  - message{m="You are the target!"}
  - skilltgt{t=@PIR{r=5;limit=1;sort=nearest}}
  - message{m="You were the closest player to the target!"}
  - skilltgt{t=@Self}
  - message{m="Back on the original caster."}
```

## How it works

MythicMobs gives every mechanic its own copy of the skill's targets, so a mechanic cannot change
what the next line sees. StarScript therefore rewrites the list when the script loads: the lines
after a `skilltgt` become a hidden skill, and the `skilltgt` line becomes
`skill{s=<hidden>} @Targeter`. The behavior is exactly that of a hand-written skill hop,
including conditions, delays and chance on later lines. Several `skilltgt` lines chain.

## Fields

| Field | Aliases | Description | Default |
|-------|---------|-------------|---------|
| target | t, targeter | Targeter that supplies the new inherited targets. May also be written after the mechanic as `skilltgt @Targeter`. | `@targeted` (no change) |

Conditions written after the line (`skilltgt{t=@X} ?cond`) decide only whether the target changes.
When they pass, the rest of the skill runs on `@X`. When they fail, it runs on the current targets.
The conditions are checked once, before the switch, so `?@` target conditions check the current
targets, not the new ones. To stop the rest of the skill instead, put the condition on a separate
`skill{s=...}` line or in the script's `Conditions:`. `?~` conditions check the trigger.

## With `PreSkills:`

In a script, put `skilltgt` in [`PreSkills:`](Skills-Scripts) to choose the target before
`TargetConditions:` is checked:

```yaml
cmd_thing:
  PreSkills:
  - skilltgt{t=@uuid{u=<skill.var.focus>}} ?varisset{var=focus}
  TargetConditions:
  - entitytype{types=PLAYER}
  Skills:
  - message{m="<caster.name> picked you."}
```

## Notes

- It works in script `Skills:` lists (and their `~trigger` groups), in plain MythicMobs skill files
  and packs, and inside inline `skill{s=[...]}` blocks. For MythicMobs-owned skills the cut is made
  once everything has loaded (after every `/mm reload`), so the hidden tail skills are named
  `<Skill>__mmtgtN`.
- In a mob's `Skills:` list every line is its own trigger binding, so `skilltgt` applies to the
  lines that share its trigger: `- skilltgt{t=@PIR{r=5}} ~onAttack` hands every later `~onAttack`
  line of that mob the new targets. `~onSignal:` lines group the same way. `~onTimer` lines keep
  their own intervals, so `skilltgt` does nothing there and logs an error; use
  `skill{s=...} @Targeter` instead.
- Targeters such as `@PIR` resolve exactly as they do on a `skill{}` hop, so their search center is
  the hopped skill's origin, not necessarily the previous target.
- A `Cooldown:`/`Conditions:` on the script applies once, to the start of the script, not to each tail.
  `TargetConditions:` is checked against the starting target, unless the `skilltgt` is in `PreSkills:`.
  `PreSkills:` themselves run before `Conditions:` and `Cooldown:`.

## See Also

- [Custom Commands](Skills-CustomCommands)
