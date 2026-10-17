# Persistent workflows and quests

Workflows turn a named script into a saved sequence of stages, objectives and
deadlines. Progress belongs to a player, party, guild or server owner key and
survives disconnects and restarts. **The runtime, YAML definitions, mechanics and
quest starter work on Free and Premium.** Premium adds visual stage authoring in
the normal editor and a live inspector under **Diagnostics → Workflows**.

| Capability | Free | Premium |
| --- | --- | --- |
| YAML workflow definitions, persistent objectives and deadlines | Included | Included |
| Player, party, guild and server owner keys | Included | Included |
| Workflow mechanics and recovery controls | Included | Included |
| `/ss create quest <Name>` starter | Included | Included |
| Visual stage graph and objective inspector | Unavailable | Included |
| Studio run inspection and administrative actions | Unavailable | Included |

## Try the quest starter

Run `/ss create quest ZombieHunt`, then `/ss validate` and `/ss reload`. Creating a
starter writes a YAML file without replacing an existing file. The other `/ss
create` templates remain Premium features. Premium Studio also offers **StarScript
· Persistent quest** in the New dialog; this creates a normal editor draft.

The starter provides `/zombiehuntaccept` and `/zombiehuntclaim`. Accept the quest,
defeat three zombies, then claim it. Its real `~onEntityKill{entity=ZOMBIE}` hook
counts the player's zombie kills. The claim signal only matches the claim stage,
so claiming early does not skip the hunt. The reward adds ten `quest_coins` through
normal persistent storage and displays a message. `Repeatable: false` keeps an
ordinary second accept from creating another reward run. There is no player
command that grants progress directly.

## Define a workflow

Place `Workflow` inside a named script in the normal scripts folder or a supported
script pack. The containing script's name is the workflow ID.

```yaml
ZombieHunt:
  Workflow:
    Version: 1
    Scope: player
    Repeatable: false
    Start: hunt
    Stages:
      hunt:
        Name: Defeat three zombies
        Objectives:
          zombies:
            Signal: zombie_killed
            Count: 3
        Next: claim
      claim:
        Name: Claim your reward
        Objectives:
          claim:
            Signal: claim
            Count: 1
        Next: reward
      reward:
        EnterSkill: ZombieHuntReward
        Next: '$complete'
  Skills:
  - workflowsignal{workflow=ZombieHunt;signal=zombie_killed;amount=1} @self ~onEntityKill{entity=ZOMBIE}

ZombieHuntReward:
  Skills:
  - incrementstorage{key=quest_coins;amount=10} @self
  - message{m="<green>Quest complete!"} @self
```

Start the example from a normal player command, menu or event with
`workflowstart{workflow=ZombieHunt} @self`. Send
`workflowsignal{workflow=ZombieHunt;signal=claim} @self` from the claim command or
menu. Signals update matching objectives in the current stage; unmatched signals
are recorded without inventing progress. Counts stop at the objective target.

| Definition field | Behavior |
| --- | --- |
| `Version` | Definition format version; only `1` is supported. Defaults to `1`. |
| `Scope` | `player`, `party`, `guild` or `server`; default `player`. |
| `Repeatable` | Default `false`. Starting an existing run ordinarily returns that run. A repeatable terminal run needs explicit `restart=true` to start again. |
| `Start` | Initial stage ID; defaults to the first declared stage. |
| `Stages` | Named stage mapping, up to 128 stages. |

Stage IDs are case-sensitive, start with a letter or underscore and accept
letters, numbers, underscores, dots and hyphens, up to 64 characters. Objective IDs
use the same format. Signal names accept up to 128 characters. A run retains the
definition snapshot and hash it started with. Editing or reloading the current
YAML does not silently rewrite existing runs; a new run uses the newly loaded
definition. The stage graph is pinned, but `EnterSkill` resolves its currently
loaded skill implementation; it does not preserve an old copy of that skill's
YAML or provider code.

## Stages, branches and time

Every named stage is a durable checkpoint. `EnterSkill` names a loaded skill that
the real runtime dispatches when entering that stage. It follows normal skill
conditions, cooldowns, target behavior and side effects. An empty stage with no
entry skill can advance automatically; automatic cycles are rejected.

| Stage field | Behavior |
| --- | --- |
| `Name` | Display name, up to 128 characters. |
| `EnterSkill` | Loaded skill name, rather than an inline mechanic expression. |
| `Objectives` | Up to 32 objectives, each with `Signal`, `Count` and optional `Next`. |
| `Require` | `all` by default, or `any`. |
| `Next` | Stage reached when objectives complete; defaults to `$complete`. `$fail` ends with failure. |
| `DeadlineSeconds` | Wall-clock stage deadline from 1 to 31,536,000 seconds. |
| `OnTimeout` | Timeout stage, `$fail` or `$complete`; defaults to `$fail` and requires a deadline. |

An objective `Count` is 1–1,000,000. With `Require: all`, every objective must reach
its count. With `Require: any`, the first completed objective wins and its optional
`Next` can choose a branch. Objective-specific `Next` requires `Require: any`.
Use `workflowadvance` from a normal condition-controlled skill for other branch
decisions.

Deadlines store an absolute timestamp. A stopped server does not freeze the
wall-clock deadline; elapsed deadlines are handled after the runtime resumes.
In-flight entry dispatch is reconciled before it is timed out underneath its
acknowledgement.

An entry skill's accepted dispatch is not proof that its delayed mechanics have
finished. Put durable waiting into objective signals and deadlines. A normal
`delay` inside a skill remains ordinary runtime work and is not resumed from the
middle after a restart.

## Ownership and mechanics

Player workflows use the target player's UUID, or the player caster when no target
is supplied. Server workflows use the literal `server` owner by default. Party and
guild workflows require an explicit stable `owner` key; StarScript does not infer
membership from a display name or automatically connect a party/guild provider.
Your scripts choose which members may signal a shared owner.
An explicit server owner key creates a separate campaign or instance channel.
These channels share the same local runtime and database ownership lease.

```yaml
- workflowstart{workflow=ZombieHunt} @self
- workflowsignal{workflow=ZombieHunt;signal=zombie_killed;amount=1} @self
- workflowadvance{workflow=ZombieHunt;stage=claim} @self
- workflowcancel{workflow=ZombieHunt} @self
- workflowrecover{workflow=ZombieHunt;decision=ack} @self
# A shared owner key must come from your party or guild integration:
- workflowsignal{workflow=GuildCampaign;owner=guild-42;signal=boss_defeated;amount=1} @self
```

`workflow` also accepts `w` or `id`; `owner` accepts `key`; `signal` accepts `event`;
and `stage` accepts `to`. Signal `amount` defaults to one. `workflowrecover`
accepts `decision=ack`, `retry` or `cancel`. An explicit `request`/`requestid`
identifier deduplicates a mutation; the same request ID with different inputs is
rejected. Without one, the mechanic generates a new UUID. `var` defaults to
`workflow_request_id` and receives the request ID.

Mechanics enqueue database work. A returned request ID identifies the queued
operation, rather than proving that its stage or reward already completed. Do not
depend on the next skill line immediately seeing a completed asynchronous
workflow transition.

## Recovery

The runtime persists the entry claim before dispatching external skill effects.
An interrupted or failing entry can therefore require review instead of replaying
a reward blindly. Runtime side effects and the workflow database are not one
transaction.

| Status | Meaning |
| --- | --- |
| `ENTRY_PENDING` | Entry dispatch is queued or deferred. |
| `ENTRY_IN_FLIGHT` | An entry claim was persisted and dispatch is being acknowledged. |
| `WAITING` | Waiting for objectives or the deadline. |
| `PAUSED_BLOCKED` | Normal entry checks blocked dispatch; inspect the reason. |
| `PAUSED_RECOVERY` | Interrupted or possibly partial entry effects need reconciliation. |
| `COMPLETE`, `FAILED`, `CANCELLED` | Terminal run states. |

If the database saves an entry claim but its response is lost before the host
queues the skill, the run can remain `ENTRY_IN_FLIGHT`. StarScript does not
dispatch it again automatically. Restart the server to reconcile that uncertain
claim into `PAUSED_RECOVERY`, then inspect the game state before choosing recovery.

For a paused run, review its history and the actual game state. **Acknowledge**
marks the entry handled without dispatching it again. **Retry** attempts entry
again and can repeat effects. **Cancel** ends the run without undoing prior world,
inventory or storage changes. Recovery uses the current persisted revision;
stale administrative edits are rejected.

## Administrative commands

`/ss workflow` is available in both editions with `starscript.admin`. Use console
or an administrator account to inspect and reconcile saved runs:

| Command after `/ss workflow` | Purpose |
| --- | --- |
| `list [definition\|*] [page]` | Page through saved runs. |
| `info <runUUID> [historyPage]` | Inspect a run and its paged history. |
| `request <requestUUID>` | Look up a persisted mutation receipt. |
| `start <definition> <owner\|player\|self> [--actor <player\|UUID>] [--restart]` | Start a run, or explicitly restart an eligible repeatable quest. |
| `signal <runUUID> <signal> [amount]` | Send objective progress. |
| `advance <runUUID> <stage\|$complete\|$fail>` | Move a run to an explicit stage or terminal state. |
| `cancel <runUUID>` | End a run without undoing effects. |
| `recover <runUUID> <ack\|retry\|cancel> <observedRevision>` | Reconcile a paused entry using its observed revision. |

All mutations accept `--request <UUID>` for an exact retry. `signal`, `advance`
and `cancel` also accept `--revision <number>` to reject a stale update. Preserve
the request UUID printed by the command when checking an uncertain result.
Party and guild owner keys must come from your integration; `--actor` selects
the player context used for entry skills.

## Premium Studio tools

The normal **YAML / Visual graph** toggle includes a workflow stage view for a
definition with `Workflow`. Add or edit stages, objectives, next-stage links,
entry skills and deadlines in the same YAML draft. Save and reload explicitly to
load definition changes. **View progress** opens the runtime inspector filtered
to that definition.

Under **Diagnostics → Workflows**, filter runs by definition, scope, owner and
status. Select a run to see its saved stage, objective counts, deadline, revision,
recovery reason and complete paged history. The inspector refreshes every five
seconds while visible; **Auto refresh** can turn this off. History is displayed in
pages of 50 events. **Export snapshot** includes the run and the displayed history
page with its offset and total.

**Start a workflow** requires an explicit definition and owner key. Tick **Restart
a repeatable workflow** only when intentionally starting another eligible terminal
run. The inspector does not force-reset nonrepeatable quests. An optional actor
UUID supplies the online player used for normal entry-skill context.

Inspection requires Premium, `read` and `debug`; administrative start, signal,
move-stage, cancel and recovery actions also require `write` and enabled editor
writes. Controls use an expected revision and request UUID. **Check request**
reads a receipt after an uncertain response; Studio never retries a mutation
automatically. Free users can author YAML and use the runtime mechanics and
commands without Studio.

## Storage and configuration

Both editions support these `config.yml` settings:

```yaml
Workflows:
  Enabled: true
  QueueCapacity: 2048
  MaxActiveRuns: 10000
  BatchSize: 32
  TickInterval: 20
  MaxDefinitions: 1024
```

`TickInterval` is in server ticks. Queue and batch limits bound admission and
background work; deadlines use their persisted wall-clock time. Existing storage
configuration selects SQLite or MySQL. Workflow instances, owner heads, mutation
receipts and append-only history live in the `workflow_*` database tables. History
and receipts have no automatic TTL or silent sampling. Back up this database with
the server's other persistent data.

Only one active workflow runtime can use a database at a time. MySQL holds a
dedicated `GET_LOCK` connection and SQLite uses a sibling `.workflows.lock` OS lock; a
second runtime refuses workflow initialization. Party and guild owner keys share
progress within that runtime, and do not enable concurrent multi-server workflow
execution. Disable `Workflows.Enabled` on other servers sharing that database.
With workflows enabled, MySQL reserves one extra pooled connection for this
ownership lease in addition to `Storage.MySQL.PoolSize`. SQLite keeps its normal
single database connection; the OS lock does not occupy a pooled connection.

Unavailable storage refuses new workflow work. Corrupt persisted state is not
replaced with a new empty run. Keep definitions and entry skills available while
active runs reference them, and investigate the reported error before recovery.
