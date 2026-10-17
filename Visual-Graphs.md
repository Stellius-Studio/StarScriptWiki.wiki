# Visual Graphs

Premium Studio's normal editor has a **YAML / Visual graph** toggle. Both views
edit the same active draft, and every graph change participates in editor undo.
Switching views does not save or reload. Use the editor's usual **Save** and reload
controls when ready.
The graph toolbar's **Undo / Redo** buttons use that same editor history.

## Start building

Open a script and choose **Visual graph**, then select a **Definition** and **View**.
The graph supports `Skills`, named skill lists, `Conditions`, `TargetConditions`,
`TriggerConditions`, and nested lists such as menu click handlers.

The catalog inserts mechanics after the selected node, or at the end when no node
is selected. **Custom expression** accepts a full skill or condition expression
without the YAML `-` prefix. Choose **Edit** on a node to change the expression or
use **Component parameters** for attributes. Defaults are hints; blank fields omit
the attribute. Quoted values and expressions are accepted, and custom parameters
remain in the expression.

Choose **Triggers**, **Targeters** or **Conditions** in the catalog to attach one
to the selected skill. A trigger or targeter replaces the node's existing one;
conditions can be added individually. Click an attached component to inspect its
parameters.

**Available providers only** uses the connected server's provider list. Uncheck it
to browse other providers. Missing providers and unknown components produce notices
without removing existing expressions. Check the draft against the actual installed
provider before using it on your server.

## Order and layout

Arrows between main nodes show YAML list order. Choose **Connect →**, then another
node, to move that node directly after its source. Triggers, conditions, targeters,
chance and suffixes stay attached to their expressions. Connections do not add a
wait or override event filtering.

The inspector's **↑ / ↓** buttons and **Alt + ↑ / ↓** on a focused node also change
order. **Duplicate** copies a node; **Remove** removes it. Reordering an alias before
its YAML anchor is refused.

Drag node headings to arrange the canvas, drag empty space to pan, and use **− / +**
to zoom. **Arrange** restores the vertical layout. Layout stays local to the view;
it is not saved as executable YAML. Lists over 60 nodes use explicit page controls.

## Reusable skills

In a script or skill definitions file, use **New skill** to create a named definition
with an empty `Skills` list. Other definition types can edit their existing nested
skill lists and call server skills. The
catalog's **Reusable skills** picker inserts `skill{s=Name} @self` calls from this
draft or the connected server's skill symbols. The node inspector can open a called
skill when it is defined in the same document.

## True / false branches

Choose **Conditional branches** to enter a condition and select a skill for each
outcome. The builder requires the connected MythicMobs provider. It creates a
single `switch` mechanic with one condition case and a default:

```yaml
CheckAccess:
  Skills:
    - switch{condition="permission{p=demo.use}";cases="case true=Allowed case default=Denied";uniqueresult=true} @self

Allowed:
  Skills:
    - message{m="Welcome"} @self

Denied:
  Skills:
    - message{m="You need permission"} @self
```

The generated `@self` branch checks one condition case, without separately testing
its inverse. Changing the targeter can evaluate target conditions per target: a
successful target selects the true skill, and no successful target selects the
default. **True** and **False** ports lead to the named skills, which keep the
engine's normal targeting and scheduling rules. Click an
outcome to open its definition in this draft. Select the branch node to edit the
condition and both destinations; event bindings and other parameters are preserved.

Use the expression or YAML editor for advanced switches, inline skill blocks and
condition action suffixes. Existing advanced switches are retained without conversion
into the two-outcome builder. Condition forms also expose `onpassskill` and
`onfailskill` when the provider catalog supplies them.

## Workflow stages

Persistent workflows run in both Free and Premium. Premium Studio adds stage
authoring through this same **Visual graph** toggle. Open a definition containing
`Workflow`, then choose **Workflow stages** in **View**. A workflow-only definition
opens this view automatically. To add one to an existing script definition,
choose **New section → Workflow stages → Add section**.

The left panel edits scope, start stage and repeatability, and adds named stages.
Select a stage to edit its display name, entry skill, objective waits and deadline.
Add objectives by ID, then supply each signal and count. Signal names are matched
by the runtime; use `workflowsignal` in ordinary skills to report progress, with
native conditions on that mechanic when a signal needs filtering.

Stage arrows have executable destinations:

- **Next →**, followed by a stage or terminal, writes that stage's `Next` field.
- An **All objectives** stage advances when every count is met. An **Any objective**
  stage advances when the first objective is met; that objective can choose a
  destination instead of the stage's `Next`.
- **Deadline** arrows follow `DeadlineSeconds` and `OnTimeout`. Terminal destinations
  are `$complete` and `$fail`.

An entry skill is dispatched once per stage entry. A stage without objectives
continues after entry dispatch; native delayed mechanics can still run afterward.
For a conditional stage transition, use normal native conditions or a `switch` in
the entry skill and call `workflowadvance`. The workflow graph does not evaluate
Mythic conditions itself. **Open entry skill** opens a local definition in the
ordinary skill graph.

Stage and objective IDs retain their YAML identity. The graph changes addressed
fields without rebuilding unrelated stages, comments or unknown fields. Unknown
workflow fields remain visible in configuration notices because the runtime
rejects them. Removing a start stage or a stage with incoming connections requires
rewiring those connections first. Layout changes do not reorder or execute stages.
Automatic stages that form a loop without an entry skill or objective wait show a
configuration notice.

**View progress** opens the workflow inspector filtered to the saved definition.
The graph edits the draft; existing runs retain their saved definition snapshot.
Save and reload the script before starting a run from the edited definition.

## Preserving existing scripts

The graph works on the YAML draft's nodes. Scalar edits replace their source range;
block-list operations retain item text, comments and unrelated fields. Flow-list
edits serialize that list's YAML nodes. Unknown mechanics, parameters and suffixes
are retained.

Structured mappings, sequences, non-string values and aliases inside a script list
appear as **Structured YAML** nodes. Open them in YAML to edit their contents.
Unrecognised fields remain in YAML. Invalid YAML, duplicate keys, multiple documents
or unresolved aliases prevent graph changes and leave the draft available for repair.
If the draft changes while a graph edit is being prepared, the graph refreshes first.

Add sections in YAML first for flow-mapped definitions. Adding definitions after an
explicit YAML document terminator, and some switches with complex quoting, also
requires the YAML or raw expression editor.

## Scenario traces

[Scenario Lab](Scenario-Lab) trace rows offer **Open captured source in graph**.
Studio opens the source snapshot from that run, focuses the matching node and
highlights executed source lines. Your open draft is preserved. The highlights show
the isolated scenario's execution, not a paused live server or proof of in-game
behavior for unsupported mechanics.
