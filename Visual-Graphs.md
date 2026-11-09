# Visual Graphs

Use the **YAML / Visual graph** toggle in Premium Studio to build skills as nodes.
Both views edit the same draft and share the same **Undo / Redo** history. You can
switch between them while working. Click **Save**, then reload the script when you
want to use your changes on the server.

## Start building

Open a script and choose **Visual graph**. Select the script or skill under
**Definition**, then choose the list to edit under **View**. You can edit `Skills`,
named skill lists, `Conditions`, `TargetConditions`, `TriggerConditions` and nested
lists such as menu click handlers.

Choose a mechanic from the catalog to insert it after the selected node. If no node
is selected, it goes at the end of the list. To write a line yourself, use **Custom
expression** and leave off the YAML `-` prefix.

Choose **Edit** on a node to change its expression, or use **Component parameters**
to fill in individual attributes. Default values are shown as hints. A blank field
leaves that attribute out of the expression. You can enter quoted values and
expressions, and any custom parameters already on the node are kept.

Choose **Triggers**, **Targeters** or **Conditions** in the catalog to attach one
to the selected skill. A trigger or targeter replaces the node's existing one;
conditions can be added individually. Click an attached component to inspect its
parameters.

**Available providers only** filters the catalog to providers on the connected
server. Uncheck it to browse the full catalog. The graph shows a notice for missing
providers or unknown components and keeps those expressions in your draft. Install
the required provider before using its components on the server.

## Order and layout

Arrows between main nodes show YAML list order. Choose **Connect →**, then another
node, to move the second node directly after the first. Triggers, conditions,
targeters, chance and suffixes stay attached to their expressions. Connecting nodes
only changes their order; it does not add a delay or change their event filters.

The inspector's **↑ / ↓** buttons and **Alt + ↑ / ↓** on a focused node also change
order. Use **Duplicate** to copy a node and **Remove** to delete it. A YAML alias
cannot be moved before the anchor it references. With focus in the graph, Ctrl+Z
undoes, Ctrl+Y or Ctrl+Shift+Z redoes, and Delete or Backspace removes the selected
node. While you type in a field, those keys edit the text as usual.

Drag node headings to arrange the canvas, drag empty space to pan, and use **− / +**
or Ctrl+wheel to zoom; Ctrl+wheel zooms around the pointer. **Fit** zooms and scrolls
so every node is visible, never above 100%. Nodes you drag keep their place when you
add, remove or reorder steps, and Studio remembers the arrangement for each file in
this browser. **Arrange** returns the nodes to the default layout. Node positions do
not affect the script and are never saved to the server. Lists with more than 60
nodes are split into pages.

**Hide side panels** gives the catalog's and the inspector's space to the canvas,
which helps on a small window or with a large text size. **Show side panels** brings
them back. The choice covers script and workflow graphs and is remembered in this
browser.

## Reusable skills

In a script or skill definitions file, choose **New skill** to add a named skill
with an empty `Skills` list. Use **Reusable skills** in the catalog to call a skill
from the current draft or connected server. The picker inserts
`skill{s=Name} @self`; you can change the targeter afterward.

If the called skill is in the same file, you can open it from the node inspector.
For other definition types, such as mobs, edit their existing skill lists and call
skills from there. Create new skill definitions in a script or skill definitions file.

## True / false branches

Choose **Conditional branches** to enter a condition and select a skill for each
outcome. Connect to a server with MythicMobs to use this builder. It creates a
`switch` mechanic with a true case and a default:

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

New branches use `@self`. The switch checks the condition once and uses the default
when it fails. If you change the targeter, the condition may be checked for each
target: a matching target selects the true skill, and no matching targets selects
the default. The called skills use MythicMobs' normal targeting and scheduling rules.

Click a **True** or **False** outcome to open its skill if it is in the current
draft. Select the branch node to edit the condition and both destinations. Its
event bindings and other parameters are kept.

Use the expression or YAML editor for advanced switches, inline skill blocks and
condition action suffixes. The graph keeps these advanced switches as written;
the branch form edits only the two-outcome format above. Condition forms also offer
`onpassskill` and `onfailskill` when they are available in the provider catalog.

## Workflow stages

Workflows run in both Free and Premium. Premium Studio lets you edit their stages
in **Visual graph**. Open a definition containing `Workflow`, then choose
**Workflow stages** under **View**. A definition with only a workflow opens this
view automatically. To add a workflow to an existing script, choose
**New section → Workflow stages → Add section**.

Use the left panel to set the scope, start stage and repeatability, or add stages.
Select a stage to edit its display name, entry skill, objective waits and deadline.
Add an objective with an ID, then enter the signal it waits for and the required
count. Use `workflowsignal` in your skills to report progress with that signal
name. Add conditions to the mechanic when only some events should count.

Connect stages to set what happens next:

- Choose **Next →**, then another stage or a terminal, to set the stage's `Next` field.
- An **All objectives** stage advances when every count is met. An **Any objective**
  stage advances when the first objective is met; that objective can choose a
  destination instead of the stage's `Next`.
- **Deadline** arrows show where `OnTimeout` leads after `DeadlineSeconds`.
- Use `$complete` or `$fail` to end the workflow.

The stage view has the same **Fit**, Ctrl+wheel zoom and **Hide side panels**
controls. Stages are arranged in columns by how many steps they are from the start
stage, and an ending that no stage leads to yet sits beside the other ending.
Delete or Backspace removes the selected stage, or the objective you clicked in the
inspector. The start stage, and a stage that others still lead to, are not removed.

The entry skill runs once each time a stage starts. A stage with no objectives
continues as soon as its entry skill is dispatched; it does not wait for delayed
mechanics to finish. For a conditional transition, check conditions or use a
`switch` in the entry skill, then call `workflowadvance`. The workflow graph itself
does not evaluate Mythic conditions. Choose **Open entry skill** to edit that skill
in the graph when it is in the same file.

Changing a stage's display name leaves its ID and connections intact. Editing
a stage keeps unrelated stages, fields and comments in place. Unknown workflow
fields appear in configuration notices and must be fixed before the workflow can
load. Before removing a stage, change the start stage and any connections pointing
to it as needed. Moving nodes on the canvas does not change execution order.

The graph also warns about loops made entirely of automatic stages with no entry
skills or objective waits.

**View progress** opens the workflow inspector filtered to the saved definition.
The graph edits the draft; existing runs retain their saved definition snapshot.
Save and reload the script before starting a run from the edited definition.

## Preserving existing scripts

The graph edits the current YAML draft. It keeps unknown mechanics, parameters and
suffixes, and preserves comments and unrelated fields when editing ordinary block
lists. Editing a flow-style list (`[item, item]`) may reformat that list.

Structured mappings, sequences, non-string values and aliases inside a script list
appear as **Structured YAML** nodes. Switch to YAML to edit their contents. The
graph also leaves unrecognised fields in place.

Fix invalid YAML, duplicate keys, multiple documents or unresolved aliases in the
YAML view before editing the graph. Your draft remains available while graph
editing is blocked. If the draft changes during a graph edit, the graph refreshes
before applying the change.

For flow-mapped definitions (`Name: {Skills: [...]}`), add sections in YAML first.
Use YAML to add definitions after an explicit document terminator (`...`). Some
switches with complex quoting also need the YAML or raw expression editor.

## Scenario traces

[Scenario Lab](Scenario-Lab) trace rows offer **Open captured source in graph**.
Studio opens the source snapshot from that run, focuses the matching node and
highlights executed source lines while keeping your open draft. These highlights
come from the scenario simulation. Unsupported mechanics still need testing on a
server; use live debugging to inspect an actual cast.
