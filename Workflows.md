# Persistent workflows and quests

Use workflows for quests and other scripts that need to remember their progress.
A workflow has stages, objectives and optional deadlines. Progress is saved for a
player, party, guild or server and survives disconnects and restarts.

**Workflows and the quest starter are available in Free and Premium.** Free users
configure them in YAML. Premium also includes a stage graph in the editor and a
run inspector under **Diagnostics → Workflows**.

| Capability | Free | Premium |
| --- | --- | --- |
| YAML workflow definitions, persistent objectives and deadlines | Included | Included |
| Player, party, guild and server owner keys | Included | Included |
| Workflow mechanics and recovery controls | Included | Included |
| `/ss create quest <Name>` starter | Included | Included |
| Visual stage graph and objective inspector | Unavailable | Included |
| Studio run inspection and administrative actions | Unavailable | Included |

## Try the quest starter

Run `/ss create quest ZombieHunt`, then `/ss validate` and `/ss reload`. The command
creates a YAML file and will refuse to overwrite an existing file. Other `/ss
create` templates require Premium. In Premium Studio, you can also choose
**StarScript · Persistent quest** from the New dialog to create an editor draft.

The starter adds `/zombiehuntaccept` and `/zombiehuntclaim`. Accept the quest,
defeat three zombies, then claim your reward. The `~onEntityKill{entity=ZOMBIE}`
trigger counts your kills. The claim command works once you reach the claim stage,
so using it early will not skip the hunt.

The reward adds ten `quest_coins` to persistent storage and displays a message.
With `Repeatable: false`, accepting the quest again will not create another reward
run. Players must earn the kill progress through the trigger.

## Define a workflow

Add `Workflow` to a named script in your scripts folder or a supported script pack.
The script name becomes the workflow ID. This example uses `ZombieHunt`:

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

Start the example from a player command, menu or event with
`workflowstart{workflow=ZombieHunt} @self`. Send
`workflowsignal{workflow=ZombieHunt;signal=claim} @self` from the claim command or
menu. A signal only updates objectives in the current stage that use that signal
name. Other signals appear in the run history but do not change progress. Counts
stop at the objective's required amount.

| Definition field | Behavior |
| --- | --- |
| `Version` | Definition format version; only `1` is supported. Defaults to `1`. |
| `Scope` | `player`, `party`, `guild` or `server`; default `player`. |
| `Repeatable` | Defaults to `false`. Starting an existing run returns that run. To start a finished repeatable run again, use `restart=true`. |
| `Start` | Initial stage ID; defaults to the first declared stage. |
| `Stages` | Named stage mapping, up to 128 stages. |

Stage IDs are case-sensitive and can contain up to 64 characters. Start with a
letter or underscore, then use letters, numbers, underscores, dots or hyphens.
Objective IDs follow the same rules. Signal names can contain up to 128
characters.

Each run keeps a copy of the workflow definition it started with. Editing the YAML
and reloading affects new runs; existing runs keep their stages, objectives and
deadlines. Entry skills are different: `EnterSkill` calls the currently loaded
skill, so changes to that skill also affect existing runs when they next enter
the stage.

## Stages, branches and time

Each stage saves a checkpoint. Set `EnterSkill` to a loaded skill name to cast it
when the run enters that stage. The skill uses its usual conditions, cooldowns and
targets. An empty stage with no entry skill can advance automatically. Validation
rejects automatic stage loops.

| Stage field | Behavior |
| --- | --- |
| `Name` | Display name, up to 128 characters. |
| `EnterSkill` | Name of a loaded skill to cast on entry. Inline mechanic expressions are not supported here. |
| `Objectives` | Up to 32 objectives, each with `Signal`, `Count` and optional `Next`. |
| `Require` | `all` by default, or `any`. |
| `Next` | Stage reached when objectives complete; defaults to `$complete`. `$fail` ends with failure. |
| `DeadlineSeconds` | Wall-clock stage deadline from 1 to 31,536,000 seconds. |
| `OnTimeout` | Timeout stage, `$fail` or `$complete`; defaults to `$fail` and requires a deadline. |

An objective's `Count` can be 1–1,000,000. With `Require: all`, every objective must
reach its count before the stage advances. With `Require: any`, the first completed
objective advances the stage and can choose its own destination with `Next`.
Objective-specific `Next` is only valid with `Require: any`. For branches based on
other conditions, use a skill with those conditions and `workflowadvance`.

Deadlines use real time, including time while the server is stopped. StarScript
handles an expired deadline after the runtime resumes. If a stage's entry skill
was interrupted during dispatch, the runtime resolves that entry state before
processing its timeout.

The workflow can move on after an entry skill is accepted, even if that skill
contains delayed mechanics. Use objectives and deadlines when the workflow needs
to wait for something. A skill's normal `delay` will not resume from the middle
after a restart.

## Ownership and mechanics

Player workflows use the target player's UUID, or the caster's UUID when the
caster is a player and no target is supplied. Server workflows use `server` as
their default owner key. Give a server workflow a different owner key if you need
separate campaigns or instances.

Party and guild workflows need a stable `owner` key from your integration, such as
`guild-42`. StarScript does not look up membership through a party or guild
provider. Your scripts must supply the shared key and decide which players may
send progress to it. These shared workflows run on the same local runtime; they
do not create a cross-server service.

```yaml
- workflowstart{workflow=ZombieHunt} @self
- workflowsignal{workflow=ZombieHunt;signal=zombie_killed;amount=1} @self
- workflowadvance{workflow=ZombieHunt;stage=claim} @self
- workflowcancel{workflow=ZombieHunt} @self
- workflowrecover{workflow=ZombieHunt;decision=ack} @self
# A shared owner key must come from your party or guild integration:
- workflowsignal{workflow=GuildCampaign;owner=guild-42;signal=boss_defeated;amount=1} @self
```

The parameter aliases are `w` or `id` for `workflow`, `key` for `owner`, `event`
for `signal`, and `to` for `stage`. Signal `amount` defaults to one.
`workflowrecover` accepts `decision=ack`, `retry` or `cancel`.

Each operation has a request UUID. Supply `request` or `requestid` when a retry
must refer to the same operation. Reusing that UUID with the same inputs avoids
applying the change twice; using it with different inputs is rejected. Without an
explicit UUID, the mechanic creates one. The ID is written to the skill variable
named by `var`, which defaults to `workflow_request_id`.

Workflow mechanics queue their database work. Receiving a request ID means the
operation was queued, so the next skill line may run before the stage changes or
the reward is cast. Use the request ID to check the result if needed.

## Recovery

Before casting a stage's entry skill, StarScript saves that it is about to do so.
If a shutdown or error interrupts the cast, the run may pause for review. A reward
could have reached the player even when its completion was not saved, so the
runtime will not automatically cast an uncertain entry again.

| Status | Meaning |
| --- | --- |
| `ENTRY_PENDING` | The entry skill is waiting to be dispatched. Signals already count toward the stage's objectives. |
| `ENTRY_IN_FLIGHT` | The entry was saved as started and is waiting for its dispatch result. |
| `WAITING` | Waiting for objectives or the deadline. |
| `PAUSED_BLOCKED` | Entry checks blocked the skill. Inspect the reason before continuing. |
| `PAUSED_RECOVERY` | An interrupted entry needs review because some effects may already have happened. |
| `COMPLETE`, `FAILED`, `CANCELLED` | The run has ended. |

If the database response is lost after saving the entry as started, the run can
remain `ENTRY_IN_FLIGHT` even when the skill was never queued. Restart the server
to move this uncertain entry into `PAUSED_RECOVERY`, then check what happened in
game before choosing a recovery action.

Review the paused run's history and check the player's inventory, storage or other
affected game state. **Acknowledge** treats the entry as handled and continues
without casting it again. **Retry** casts the entry again, which can repeat a
reward or other effects. **Cancel** ends the run and leaves earlier world,
inventory and storage changes in place.

Recovery requires the run's current revision. If another action changed the run
since you inspected it, refresh it before trying again.

## Administrative commands

Use `/ss workflow` from the console or an administrator account with
`starscript.admin`. These commands are available in both editions:

| Command after `/ss workflow` | Purpose |
| --- | --- |
| `list [definition\|*] [page]` | Page through saved runs. |
| `info <runUUID> [historyPage]` | Inspect a run and its paged history. |
| `request <requestUUID>` | Look up the saved result of an operation. |
| `start <definition> <owner\|player\|self> [--actor <player\|UUID>] [--restart]` | Start a run, or explicitly restart an eligible repeatable quest. |
| `signal <runUUID> <signal> [amount]` | Send objective progress. |
| `advance <runUUID> <stage\|$complete\|$fail>` | Move a run to an explicit stage or terminal state. |
| `cancel <runUUID>` | End a run without undoing effects. |
| `recover <runUUID> <ack\|retry\|cancel> <observedRevision>` | Recover a paused entry using the revision shown when you inspected it. |

Commands that change a run accept `--request <UUID>` to retry the same operation.
`signal`, `advance` and `cancel` also accept `--revision <number>` to reject an
update if the run has changed. Keep the request UUID printed by the command so
you can look up its result if the response is unclear.

For party and guild workflows, supply an owner key from your integration.
`--actor` selects the player used as the context for entry skills.

## Premium Studio tools

Open a script containing `Workflow` and switch from **YAML** to **Visual graph**
to edit its stages. You can change objectives, next-stage links, entry skills and
deadlines in the graph; those changes update the same YAML draft. Save and reload
to load the new definition. **View progress** opens the run inspector for that
definition.

Under **Diagnostics → Workflows**, filter runs by definition, scope, owner or
status. Select a run to see its stage, objective counts, deadline, revision,
recovery reason and history. History has 50 events per page. **Download snapshot**
includes the selected run and the history page currently displayed, with that
page's offset and the total number of events.

The inspector refreshes every five seconds while visible. Turn off **Auto refresh**
to inspect a run without the display updating.

To use **Start a workflow**, enter its definition and owner key. Tick **Restart a
repeatable workflow** to start a finished repeatable run again. This cannot reset
a nonrepeatable quest. Supply an actor UUID when the entry skill needs an online
player as its context. UUID fields suggest online players by name, and **Copy**
buttons copy a run's ID, owner key and request ID.

Viewing runs requires Premium and the editor's `read` and `debug` permissions.
Starting, signalling, moving, cancelling or recovering a run also requires `write`
and enabled editor writes. Studio submits the run's revision and a request UUID
with each change. If a response is lost, use **Check request** to look up the
result; Studio will not automatically submit the change again. **Cancel run**,
**Move stage** and **Apply recovery** ask you to confirm first, naming the run, its
owner and its current stage. When an action is unavailable, a line beside the
buttons says why.

Free users can configure workflows in YAML and manage them through mechanics and
commands.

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
  Retention:
    ReceiptDays: 0
    HistoryDays: 0
```

`TickInterval` is measured in server ticks. `QueueCapacity` limits queued work, and
`BatchSize` limits how much background work is processed in one batch. Deadlines
still use real time.

Workflows use the SQLite or MySQL database selected in your storage configuration.
Runs, owner records, request results and history are stored in the `workflow_*`
tables. History and request results are kept forever by default. Set `Retention.HistoryDays`
or `Retention.ReceiptDays` to delete rows older than that many days; run state itself is
never deleted. A request id is only recognised as a repeat while its receipt still exists, so
leave `ReceiptDays` at `0` if scripts reuse a fixed request id to make something happen once.

If the database connection drops, workflows pause and reconnect on their own; entries that
were being dispatched at that moment are reconciled the same way as after a restart. Include this
database in your server backups.

Only one server can run workflows against a database at a time. Disable
`Workflows.Enabled` on other servers sharing that database. Shared party and guild
keys do not change this restriction.

MySQL enforces this with a dedicated `GET_LOCK` connection and reserves one extra
pooled connection beyond `Storage.MySQL.PoolSize`. SQLite uses a `.workflows.lock`
file beside the database and keeps its normal single database connection. A
second runtime will refuse to start workflows while the first holds the lock.

If storage is unavailable, StarScript refuses new workflow operations. If saved
state is corrupt, it reports an error and leaves the stored run in place. Keep
definitions and entry skills available while runs still use them, and investigate
storage errors before attempting recovery.

## Restoring progress through the Java API

`WorkflowService.checkSavedQuest(SavedQuest)` validates a player checkpoint and returns the loaded definition hash. A checkpoint includes the definition ID, owner UUID, stage, objective counts, and optional deadline as epoch milliseconds. The stage must have pending objectives, or be `$complete` or `$fail`. Terminal checkpoints carry no counts or deadline.

Pass the checked definition hash to `restoreSavedQuests`. It accepts 1–32 checkpoints, leaves existing owner runs intact, and returns inserted, existing and replayed counts. This records the saved state without firing the stage's entry, reward or failure skills. An active restored run resumes from that stage and its original deadline.
