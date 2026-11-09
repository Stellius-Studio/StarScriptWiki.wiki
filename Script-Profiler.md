# Script Profiler

**Requires StarScript Premium.** The profiler shows how much observed execution time comes
from each script, which mechanics and conditions cost the most, and which Java calls were
sampled while scripts were busy. Results are available through `/ss profile`, the built-in
[Studio panel](Web-Editor), and the authenticated [Editor API](Editor-API).

For a chronological skill-call and variable-value readout, use [Live Debugging](Live-Debug).
It has its own capture controls and coverage limits.

## Capture a problem

```text
/ss profile start * 60
/ss profile show
/ss profile stop
```

The profiler observes normal script execution. Trigger the event that seems slow while the
capture is running. Use `/ss test ScriptName` only when you intend to run that script.
In Studio, open **Profiler**, choose a script or `*`, set a duration and click **Start capture**.
The panel refreshes a running report every two seconds while the Profiler tab is open.

Only one capture runs at a time, shared by commands and all API clients. Choose one script
with `/ss profile start ScriptName 30`, or capture all scripts and filter the resulting views.
A selected script includes observed nested calls during its dispatch. A nested script's
independent, later continuation is included only if it matches the selected filter; use `*`
when following work across multiple delayed scripts.

The capture stops at its duration, when requested, or when scripts reload. Its report stays
in memory until another capture replaces it, `/ss profile clear` clears it, or the plugin
stops. **Download report** saves JSON for later use with **Open report**. Nothing is uploaded
to a public report service automatically.

## Read the totals

| Measurement | Meaning |
|-------------|---------|
| Active execution | Sum of observed self time across scripts and components. Nested work contributes once. |
| Main thread | Observed execution on the server thread. Blocking I/O and lock waits inside a measured call count as wall time. |
| Async execution | Observed work on other threads. Concurrent calls can overlap in real time. |
| Script dispatches | Completed calls through the instrumented StarScript skill dispatch paths. |
| Errors | Exceptions that escape a measured dispatch. Errors handled internally are not necessarily exceptions here. |
| Capture window | Real elapsed time covered by the capture. |

These are **wall-clock timings, not CPU percentages**. If two async workers each spend
100 ms on a task at the same time, the report can show 200 ms of execution during 100 ms
of elapsed time. A sleeping or blocked Java frame is different from CPU-intensive work;
use the stack view's thread state to help interpret it.

A script's **active time** includes the self time of its observed components and delayed
continuations, but excludes time attributed to nested StarScript scripts. Its **dispatch
total** is inclusive: it includes nested calls made before that dispatch returns. Do not
add inclusive dispatch totals together. Dispatch averages, maximum and p95 describe those
dispatches, not the complete lifetime of a delayed cast. The p95 value is an upper histogram
bound, rather than an exact stored percentile.

Calls through `executeIfUsable` include their input/condition checks and can include a
rejected dispatch attempt. For StarScript's event dispatcher, preliminary checks have
separate component timings; only a usable skill enters its dispatch. Direct `execute`
calls to StarScript's registered skills are also measured. A call count does not prove
that a target was affected.

## Views

| View | Use it to answer |
|------|------------------|
| Scripts | Which scripts contribute the most active time? How often do they dispatch? |
| Hotspots | Which observed component has the most self time, total time or largest call? |
| Call tree | Which script or mechanic called the expensive component? |
| Flame graph | How is execution time divided among a call's children? Click a frame to focus it. |
| Java stacks | Which Java methods were sampled during an expensive call, and was the thread running or waiting? |

In the Scripts and Hotspots tables, click a column header to sort by it and click
again to reverse. Headers stay visible while you scroll, and a note says when a long
list is cut short. While a capture runs, its status shows elapsed and total time.

Hotspots merge the same component across calling paths. The call tree keeps those paths
separate. Mechanics, condition evaluation and checks appear with source locations; custom
YAML targeters get a targeter component when they resolve inside a measured call. Native
target resolution is included in the mechanic's time, with internal Java calls visible
when caught by stack sampling.

The timeline groups completed scope time by its starting second. It is not a tick-duration
chart or a TPS measurement. Search narrows scripts and components; tree search retains
ancestors so you can see the calling context. The thread filter applies to execution
timings. Java stacks show their own actual thread names and states.

## Scheduled work and coverage

Observed mechanics that resume after a `delay` still contribute to the owning script's
active total. The scheduled gap itself does not count as execution. A root mechanic in
the call tree can therefore represent a continuation after its original dispatch returned.
There is no invented parent timing spanning that wait.

MythicMobs depends on the concrete types of native delay, cancel and waitable mechanics.
Those remain unchanged. Their internals, unwrapped callbacks and work independently
scheduled inside another mechanic may not have separate timings. Native MythicMobs skills
do not automatically receive a StarScript row, though work called synchronously by a
StarScript mechanic contributes to that mechanic's time.

Java sampling examines the server thread and threads currently inside an instrumented
scope. It does not sample every JVM worker or replace a full JVM profiler. Samples without
a script label are server context, not evidence that StarScript caused that work. Approximate
stack time is sample count multiplied by the configured interval; it is independent of
the measured execution totals and must not be added to them.

Source indices such as `Skills[2]` refer to the executable mechanic list. A trigger-specific
group can have a shorter list than the original YAML, so use the recorded mechanic text
to locate the corresponding authored line. These are not physical file line numbers.

Scopes still open when capture ends are omitted from dispatch totals; completed children
can already appear. Capacity limits also omit samples. The report shows an omitted-sample
count and coverage notes. A capture with these omissions represents partial measured work.
Capturing, sampling and rendering reports have overhead; capture only as long as needed.

## Configuration

```yaml
Profiler:
  Enabled: true
  MaxSeconds: 600
  MaxScripts: 2048
  MaxNodes: 16384
  MaxDepth: 64
  SampleStacks: true
  SampleIntervalMillis: 20
  MaxStacks: 4096
```

Restart after changes. `Enabled: false` disables starting captures and the profile API.
Nothing records automatically at startup. These settings are included only in the Premium
default config; adding them to Free does not enable profiling.

Set `SampleStacks: false` to collect only instrumented timings. This removes Java stack
sampling while retaining the capture timeout and the script/component views.

| Limit | Accepted range |
|-------|----------------|
| `MaxSeconds` | 1–3,600 seconds |
| `MaxScripts` | 1–10,000 distinct script names |
| `MaxNodes` | 32–100,000 distinct call-tree nodes |
| `MaxDepth` | 8–256 measured nesting levels and sampled stack frames |
| `SampleIntervalMillis` | 10–1,000 ms |
| `MaxStacks` | 1–20,000 distinct sampled stacks |

Values outside these ranges are clamped. Reports can contain script text, filenames and
Java class names. Review exported reports before sharing them.

The viewer's call-tree, hotspot and flame-graph approach is inspired by
[Spark's public viewer](https://github.com/lucko/spark-viewer). StarScript uses its own
implementation and report format; it does not import `.sparkprofile` files or bundle Spark.
