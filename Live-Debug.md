# Live Debugging

**Requires StarScript Premium.** The **Live debug** tab in Studio shows skill calls
and the values returned by placeholders and variables as they run. Use it to follow
a skill through its calls or check what a value such as `<skill.var.damage>` contains.

## Start a capture

1. Open [Studio](Web-Editor#enable-the-built-in-panel) with `/ss editor` and select
   **Live debug**.
2. Set **Root skill** to `*`, or enter a skill name to narrow the output.
3. Choose a duration. Start with 30 seconds and tick **Capture variable values**
   if you want to see values.
4. Click **Start capture**, then use the command, hit the mob, or trigger the event
   you want to check.

Starting a capture does not cast anything. Run the skill normally while it records;
the status shows elapsed and total time.
Click **Stop** to finish early, or **Download capture** to save the output as JSON.

Only one capture can run at a time. It belongs to the session that started it;
other sessions cannot read or stop it. Read-only `/ss editor read` sessions do not
include live debugging.

Live-debug listeners and placeholder interception start only after **Start capture**.
They stop when you click **Stop**, disconnect, lose your session, or reach the capture
duration. Closing the browser, hiding its tab, or losing the connection stops the
capture after 30 seconds without a readout update. Switching between Studio's own
tabs keeps a running capture connected while the browser tab stays visible.

Stopping restores the observed skills and placeholder parsers. Opening Studio alone
does not start a capture. Normal scripts, profiling and other debugging commands keep
their own behavior.

## Choose the root

| Root skill | Captures |
|------------|----------|
| `*` or empty | All supported skills and installed addons. |
| `WelcomeMessage` | That StarScript script, or a Mythic skill if no script has that name. |
| `mythic:FireBurst` | The Mythic skill `FireBurst`. |
| `MythicEnchants:mythicenchants:fire` | The enchantment `mythicenchants:fire`, including its namespace. |
| `MythicCrucible:FlameSword` | Skills on the Crucible item `FlameSword`. |
| `MythicRPG:Fireball` | The RPG spell `Fireball`. |
| `MythicRPG:global` | RPG global triggers and timers. |

Use your loaded skill, item, spell or enchantment IDs. Names are case-insensitive,
but must match in full; display names and patterns such as `Fire*` do not work.

The optional **Caster UUID** field narrows the capture to one entity, and suggests
online players by name. For a mob's
`~onDamaged` skill, the caster is the mob, even when a player caused the damage.
Leave this field empty if you are unsure which entity is casting.

## Read the output

Each cast gets one expandable row. Open it to see the checks, targets, dispatch
steps and captured values. Several steps with the same cast number belong to
that run. Separate cast numbers stay separate, even for the same skill and caster.

The step labels are color-coded:

- **Green:** a captured value or passed condition.
- **Amber:** a skipped value, failed condition or blocked step.
- **Red:** an evaluation error.

For example, `message{m="<caster.health>"} @self` on a zombie shows an amber
**Values skipped** label at target selection. The message needs a player recipient,
so it never reads `<caster.health>` for that mob. The row names the affected
placeholders. Mixed player/mob targets show **Some values skipped**; player values
can still appear in green. This check also covers `actionmessage` and
`randommessage`. An explicit message audience or a location target can take a
different evaluation path, so those are left alone.

Zero observed values by itself is not an error. A line may contain only literal
text, or an evaluation may be outside Studio's coverage. Studio only gives a
specific skip reason when it can identify the mechanic's recipient check.

A value row looks like this:

```text
+1520ms  #12  HealthReadout  [main]  PLACEHOLDER RESOLVED
  Mythic:HealthReadout Skills[1] message{m="Health: <caster.health>"} @trigger
  <caster.health> => "18.0" (String)
```

This says `<caster.health>` returned `18.0` during cast `#12`, 1.52 seconds into
the capture. `Skills[1]` is the first entry in the skill's YAML list. `[main]` means
it ran on the server thread; `[async]` means another thread.

Child skills and delayed lines share a cast number when Mythic carries their skill
data forward. A plugin that creates fresh skill data may start a separate cast.
If Studio cannot identify the skill or line, it labels that part unavailable.

| Row | Meaning |
|-----|---------|
| `SKILL CALL` | The skill was called. |
| `SKILL QUEUED` / `SKILL CANCELLED` | Its Mythic skill event continued or was cancelled. |
| `LINE READY` | The checks before this line passed. |
| `LINE DISPATCHED` / `MECHANIC DISPATCH` | The mechanic reached dispatch. This does not confirm that it affected a target. |
| `PLACEHOLDER RESOLVED` | A Mythic placeholder returned a value. |
| `VARIABLE READ RESOLVED` / `EXPRESSION RESOLVED` | StarScript read a variable or resolved an expression. |
| `PLACEHOLDER ERROR` | An error escaped the placeholder evaluation. |

A queued or dispatched line may still have delayed work to do. For execution timings
and slow mechanics, use the [Script Profiler](Script-Profiler).

### Targets and conditions

Target rows show entity types, names, UUIDs and world coordinates. Player targets
use their player name. Location targets include coordinates, yaw and pitch.
These describe the targets at that step; later conditions or a fallback can change
them. Casters have the same details, captured at each step. Value rows also identify
their target when the placeholder provides one.

Condition results include the condition text, its list index and whether it checked
the caster, trigger or targets. Failed conditions appear on the cast summary too.
Expand the row to see the entity checked or the target lists before and after the
condition. **Condition filtered targets** means some targets were removed but
execution could continue with those remaining.

Results reflect Mythic's condition action. For example, `CANCEL` reverses the
predicate's result, so the action is shown beside the status. Only conditions that
actually ran get a result; a later condition skipped after an earlier failure has
none. Debugging does not run the checks again.

Each target list shows up to 20 entities and 20 locations, with a count for omitted
entries. Entity details that cannot safely be read off the server thread are marked
unavailable. Target and condition details work with value capture turned off.

### What the values mean

Values come from the skill's actual execution. Studio does not run placeholders or
conditions again to obtain them. A variable that is never read will not have a value row.

Mythic placeholders return strings, so a number can appear as `"18.0" (String)` before
the mechanic converts it. StarScript expressions can also show numbers, booleans, lists
and maps. Long strings and large collections are shortened; unsupported Java objects
show their type. If Mythic handles an error by returning a default, that default is
what Studio records.

## Display controls

Use **Windows** to open **Execution**, **Casters**, **Targets**, **Conditions** or
**Values** separately. Keep **Condensed** open for the full capture in one place.
You can show any combination, scroll each window independently and drag its bottom
edge to adjust the height. The Casters window shows the latest matching snapshot
for each cast; the event rows retain the caster's details at that particular step.

Search, **Show values**, **Follow output** and **Pause display** apply across the
windows. You can switch windows and search the frozen output while paused. Hiding
a window only hides its display. Capture continues, and **Download capture** still
includes every retained event.

| Control | What it does |
|---------|--------------|
| **Group by cast** | Shows one expandable row per cast. Turn it off for all events in arrival order. |
| **Show values** | Shows or hides value rows already being collected. |
| **Search** | Filters skills, source text, variables and values, and opens matching casts. |
| **Follow output** | Scrolls to the newest row. |
| **Pause display** | Freezes the view while recording continues. |
| **Discard captured events** | Clears this browser's rows without stopping the capture. Asks you to confirm first. |
| **Download capture** | Saves all retained events, including collapsed steps and hidden values. |

To stop collecting values, stop the capture and start again with **Capture variable
values** unchecked. Hiding them only changes the view.

The browser keeps up to 1,000 events or 2 MiB, whether casts are collapsed or open.
Check the counters for discarded or missed events, especially after pausing the
display or recording a busy server. A download contains the events still retained
in the browser.

## Addon and placeholder coverage

Studio follows StarScript and native Mythic skills, Enchants triggers, Crucible item
triggers and timers, RPG spells, and RPG global triggers and timers. The relevant
plugin must be installed and enabled.

The footer shows how many placeholder tokens and direct addon mechanics Studio is
watching. These are not execution counts. The addon count drops to zero when the
capture stops. Check the notes there if a plugin's definitions could not be read
or a capture limit was reached.

Some execution paths provide less detail. Cooldown, health or chance checks can reject
an addon mechanic before Studio sees it. Async skills, wait/delay/cancel lines and custom
mechanics can also lack individual steps. Direct Java variable reads in other plugins
and PlaceholderAPI's internal parsing are outside the readout.

Loaded addon definitions and cached runtime mechanics are checked once per second.
Where Mythic provides a load hook, newly created mechanics can be watched immediately.
Otherwise, their first execution can be missed. A temporary mechanic that is never
retained may not be found. Cached Enchants mechanics show the resolved line rather
than an assumed YAML line number.

## When a value is missing

Check **Capture variable values**, **Show values**, the search field and **Pause display**.
Try `*` with no caster filter, then trigger the skill again. A placeholder count above
zero means Studio has attached to parsers; it does not mean your expression ran.

Two common cases:

- **A message targets a mob.** `message{m="<caster.health>"} @self` on a zombie tries
  to message the zombie. Without an explicit audience, Mythic rejects that recipient
  before parsing the message. For a player hitting an `~onDamaged` dummy, use `@trigger`
  on the message. Keep the outer `skill{s=HealthReadout} @self ~onDamaged` call as it is;
  the dummy remains the caster.
- **The calculation already happened.** MythicEnchants can evaluate `<math:...>` before
  giving the line to Mythic. If Studio receives `bonusdamage{a=3}`, it sees the literal
  `3`. The original expression and inputs are no longer available there.

If **Live debug** is missing altogether, check that you are using Premium, a normal
administrator login and `LiveDebug.Enabled: true`. Value capture also needs
`LiveDebug.AllowValues: true`. An unsupported parser layout can prevent value capture
while still allowing execution-only captures.

## Settings and capture lifetime

These defaults are in Premium's `config.yml`. Restart after changing them.

```yaml
LiveDebug:
  Enabled: true
  AllowValues: true
  MaxSeconds: 300
  MaxRecords: 2000
  MaxBytes: 4194304
  EventsPerSecond: 200
  MaxObservedSkills: 256
  MaxObservedMechanics: 2048
  MaxParserTokens: 16384
```

`MaxSeconds` sets the longest capture. `MaxRecords`, `MaxBytes` and `EventsPerSecond`
limit the output kept on the server. The remaining limits control how many native
skills, direct mechanics and placeholder tokens Studio can watch. Try narrowing the
skill or caster filter before raising them.

A capture ends when its time runs out, you stop it, the login expires or is revoked,
or the editor shuts down. Logout, script reload and plugin shutdown also end it.
Revoked or expired logins are normally cleaned up within one second. Background
readout updates do not keep the editor's idle timer alive.

Output stays in memory and is not included in draft recovery or automatically written
to a log. Download it before leaving if you need a copy. Check the values before sharing
that file, since scripts can contain private data.

## See also

- [Web Editor](Web-Editor)
- [Script Profiler](Script-Profiler)
- [Skill Snapshots](Skill-Snapshots)
- [Commands and basic tracing](Skills-Commands)
- [Free and Premium](Free-and-Premium)
