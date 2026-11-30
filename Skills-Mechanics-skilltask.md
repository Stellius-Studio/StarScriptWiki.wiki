## Description

Schedule a named metaskill for a future wall-clock time. Pending tasks survive a restart. Player tasks wait for their owner to come online. Global tasks keep the world and position of the scheduling cast and wait for that world to load.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| op | operation | `schedule`, `status`, or `cancel`. | `schedule` |
| id | | Case-sensitive ID, 1–96 letters, digits, underscores, periods, or hyphens. | Required |
| scope | | `global` or `player`. | `global` |
| skill | s | Loaded metaskill to dispatch. | Required to schedule |
| after | in | Duration such as `45s` or `2m`. Bare numbers are seconds. | `0` |
| owner | | Explicit UUID for a player-scoped task, including an offline player. | Targeted player or caster |
| payload | | Serializable value, list, or map captured at scheduling time. | Empty |
| replace | | Replace a pending task at the same address. | `false` |
| sharedid | | Reserve the ID across scopes when scheduling. Use a global shared lookup for status or cancellation across scopes. | `false` |
| var | into | Result variable prefix. | `task` |

## Skill variables

The calling cast gets `task`, `task_pending`, and `task_remaining` in seconds. The `task` status is `SCHEDULED` or `EXISTS` when scheduling, `PENDING` or `MISSING` when checking, and `CANCELLED` or `MISSING` when cancelling. Errors also set a status, such as `UNKNOWN_SKILL` or `NO_PLAYER`. The delayed skill gets `task-id`, `task-scope`, and `task-payload`. Use `<skill.var.task-id>` in text or `$task-payload` in a typed value field.

StarScript removes the pending record before dispatching the skill. A missing skill, an offline owner, or an unloaded world leaves a due record pending. Use [delivery and job receipts](Skills-Mechanics-queuedelivery) for work that needs a retained receipt or an explicit retry.

## Example

```yaml
WorkshopNotice:
  Skills:
  - skilltask{id=workshop-notice;scope=player;skill=WorkshopNoticeDue;after=30s;payload={"message":"The bench is ready."}} @self

WorkshopNoticeDue:
  Skills:
  - collection{op=get;var=task-payload;key=message;into=notice}
  - message{m="<skill.var.notice>"} @self
```

`deferredwork{kind=task}` accepts the same options, including `op=`, `scope=`, and `after=`. `schedulejob` continues to use the [receipt-based job options](Skills-Mechanics-queuedelivery).
