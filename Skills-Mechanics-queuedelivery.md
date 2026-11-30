## Description

Queues persistent item deliveries and named delayed jobs for a player UUID. Work survives
restarts and waits for its owner to be online. `queuedelivery` delivers stored item snapshots;
`schedulejob` executes a named metaskill. `deferredwork` manages either kind, and
`claimdelivery` defaults to the manual claim action.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| id | | Required stable receipt ID, 1-80 letters, numbers, underscores or hyphens. Unique per owner across deliveries and jobs. | None |
| uuid | owner | Explicit owner UUID, including an offline player. | Targeted player, or caster |
| action | | `queue`/`add`, `claim`, `status`/`get`, `list`, `cancel`, or `retry`. `list` does not require an ID. | `queue`; `claim` for `claimdelivery` |
| kind | | `delivery` or `job` when queueing. | `job` for `schedulejob`, otherwise `delivery` |
| items | give, item, i | Delivery outputs, separated by `\|`, each optionally suffixed with `*N`. | None |
| seconds | after | Nonnegative whole seconds until due, measured by wall-clock time. | `0` |
| skill | ondeliver | Required named metaskill for a job; optional after-delivery callback for items. | None |
| auto | | Automatically deliver when ready and online. Set `false` for manual item claims. Jobs are always automatic. | `true` |
| review | | With `action=retry`, explicitly allows retrying an uncertain `REVIEW` receipt. | `false` |
| var | | Result variable prefix. | `work` |

`id`, `uuid`, `seconds`, `items` and `skill` accept placeholders. `delay` remains MythicMobs'
normal mechanic-dispatch delay; use `seconds` for the persisted due time.

Items support vanilla, MythicItem/Crucible, Nexo, ItemsAdder and output meta/PDC rules.
They are generated once at queue time and saved with their metadata. This creates rewards;
it does not remove items from the caster's inventory. Due checks run once per second.

## Receipts and retries

Receipt files live under `plugins/StarScript/deliveries/`. A repeated owner/ID returns
`DUPLICATE`, including after a successful claim or cancellation. Keep a stable ID for a
one-time reward; use distinct IDs for separate orders.

States are `PENDING`, `READY` (pending and due), `RUNNING`, `CLAIMED`, `FAILED`, `REVIEW`,
and `CANCELLED`. A missing ID reports `MISSING`. A full inventory leaves a delivery ready
without dropping or partially giving items. Automatic delivery retries when room becomes
available; manual delivery can be claimed again. Already-claimed receipts do not give again.

Jobs resolve their metaskill by name when due. The owner is caster and default target,
with `delivery-id` and `job-id` skill variables. `CLAIMED` means the job was dispatched;
delays or later effects inside that skill are not persisted as another job. Missing or
currently unusable skills enter `FAILED`; use `action=retry` after correcting them.

A crash between performing work and saving its final receipt enters `REVIEW` on restart
instead of replaying automatically. Check what was actually delivered or executed before
using `action=retry;review=true`, since a retry may repeat those effects. Item delivery
callbacks run after the claim receipt is saved and are not replayed by retrying a claim.

## Variables

`<skill.var.work>` contains the action result, such as `QUEUED`, `DUPLICATE`, `CLAIMED`,
`INVENTORY_FULL`, `OFFLINE`, `RETRY_QUEUED`, or `PERSISTENCE_FAILED`.
The prefix also exposes `_id`, `_state`, `_reason`, `_due` (Unix seconds), `_remaining`
(seconds), `_attempts`, `_count` (pending/ready count), and `_ids` (pending/ready IDs).

## Examples

```yaml
Skills:
- queuedelivery{id=first-forge-reward;items=Crucible:TemperingDust*2;seconds=30;ondeliver=RewardArrived} @self
- schedulejob{id=forge-tip;seconds=60;skill=ForgeTip} @self
```

Manual claim:

```yaml
Skills:
- queuedelivery{id=order_123;items=DIAMOND*3;auto=false} @self
- claimdelivery{id=order_123} @self
```

Manage a receipt:

```yaml
Skills:
- deferredwork{action=status;id=order_123;var=order} @self
- |-
  message{m="Order status: <skill.var.order_state>"} @self
```

See [hasdeferredwork](Skills-Conditions-hasdeferredwork), [work placeholders](Skills-Placeholders-work),
and the complete [Stellius Forge example](Examples-StelliusForge). Existing `queueskill`
continues to support its original next-join behavior.

## One-shot tasks

Use `deferredwork{kind=task}` for a named one-shot task. This mode takes the same options and returns the same variables as [skilltask](Skills-Mechanics-skilltask). Tasks use `op=schedule`, `op=status`, and `op=cancel`. The receipt modes above use `action=` and keep their existing receipt IDs and result variables.

```yaml
Skills:
- deferredwork{kind=task;op=schedule;id=workshop-reminder;scope=player;after=30s;skill=WorkshopReminder} @self
- deferredwork{kind=task;op=status;id=workshop-reminder;scope=player;var=reminder} @self
```

Read `<skill.var.reminder>` for the status and `<skill.var.reminder_remaining>` for seconds until due. For a player-scoped task, use the same player in every operation.
