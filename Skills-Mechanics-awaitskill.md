## Description

Runs a separate child skill with its own variables and resumes an optional continuation when the child reaches `op=finish`. Put the continuation in `then=`. Later sibling lines in the calling skill run normally.

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| op | | `start` or `finish`. | `start` |
| skill | s | Child skill name. Use the same name in the child's `finish` line. | Required |
| then | | Skill to call on completion with the parent context. | Empty |
| after | | Start delay in whole ticks. | `0` |
| arg.NAME | | Typed input resolved in the parent before the child starts. | Empty |

If the child is unusable, the continuation can run immediately. Each usable child path that should continue must reach its matching finish line. A returning [function](Skills-Functions) may only await synchronous work and must omit a start delay.

```yaml
WorkshopSequence:
  Skills:
  - awaitskill{skill=WorkshopTimer;then=WorkshopFinished}

WorkshopTimer:
  Skills:
  - delay 20
  - awaitskill{op=finish;skill=WorkshopTimer}

WorkshopFinished:
  Skills:
  - message{m="The timer is finished."} @self
```
