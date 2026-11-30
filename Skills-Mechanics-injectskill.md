## Description

Runs a named metaskill's `Skills:` lines with the caller's caster, targets, and cast-local variables. The next line waits for the injected fragment to finish, including any native `delay` or `wait` in that fragment. The caller can read variables the fragment sets.

| Attribute | Alias | Description |
| --- | --- | --- |
| skill | s | Required. The metaskill name, which can contain a placeholder. |

Use `injectskill` inside a metaskill or a StarScript skill list. Put targeters, delays, and repeats on the fragment's lines. Only the fragment's `Skills:` list is injected. Its configuration headers, including conditions and cooldown, apply when the fragment is cast as a separate skill.

A queue cancel in the fragment stops the caller too. Unknown targets and recursive injection stop the queue and appear in the StarScript trace. The mechanic allows up to 32 nested injections. Returning [functions](Skills-Functions) can inject a literal skill name when its entire fragment runs synchronously. Mythic's waitable condition rules apply to the injection line itself. A failed inline condition stops the queue.

```yaml
WorkshopSequence:
  Skills:
  - setvariable{var=skill.workshop_step;type=STRING;value=Preparing}
  - injectskill{s=WorkshopPrepare}
  - message{m="<skill.var.workshop_step>"} @self

WorkshopPrepare:
  Skills:
  - delay 20
  - setvariable{var=skill.workshop_step;type=STRING;value=Ready}
```