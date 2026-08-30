## Description
Opens the real client **sign-edit screen** for a player and runs a skill with the four submitted
lines bound as skill variables. Skript's "sign input" GUI.

**Requires the PacketEvents plugin.** Pure packets — the player is shown a fake sign block two
blocks below their feet; nothing in the world actually changes, and the illusion reverts the
instant the screen closes. No block-physics side effects, no cleanup risk on crash / reload.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| line1 … line4 | l1 … l4 | Default text pre-filled in the editor (placeholders resolved per cast) | "" |
| oninput   | onsubmit, skill, s | **Required.** Either a meta-skill name (`oninput=MyHandler`) or an inline `;`-separated list of skill lines. Runs with the player as caster. | none |


## Bound variables (in the `oninput` skill)
| Variable | Meaning |
|----------|---------|
| `<skill.var.sign-1>` … `<skill.var.sign-4>` | the four submitted lines (empty string if blank) |
| `<skill.var.sign-text>` | the four lines joined with newlines |


## Examples
```yaml
RenamePrompt:
  Skills:
  - opensign{line1=Enter a name;oninput=ApplyName} @self

ApplyName:
  Conditions:
  - '?!isEmpty{value=<skill.var.sign-1>}'
  Skills:
  - 'setvariable{key=nickname;scope=player;value=<skill.var.sign-1>} @self'
  - 'message{m=<green>Name set to <skill.var.sign-1>} @self'
```

Inline handler:
```yaml
QuickAsk:
  Skills:
  - 'opensign{line1=Your guess?;oninput=[- "message{m=You said: <skill.var.sign-1>} @self"]} @self'
```


## Notes
- If PacketEvents isn't installed, `opensign` isn't registered at all.
- An outstanding prompt expires after 5 minutes if the client never submits.
- There is no separate `~onSignInput` trigger — an `opensign` call carries its own inline
  handler, exactly like a menu icon's `Skills:`.


## Aliases
`signinput`, `signprompt`
