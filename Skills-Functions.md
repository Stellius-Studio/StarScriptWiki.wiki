## Introduction

Use `skillresult` when one skill needs an answer from another skill, such as a repair
amount or a price. The other skill uses `sendresult` to send that answer back.
The docs sometimes call this a **function**: it is a skill that gives back a result.

For ordinary actions such as sending a message or playing an effect, keep using
`skill{s=...}`. You only need this pair when you want to save and use an answer.

## First example: calculate a repair amount

Save both definitions in a StarScript script file, such as
`plugins/StarScript/scripts/repair.yml`:

```yaml
RepairAmount:
  Parameters:
    base: {type: int, min: 1, max: 100}
    multiplier: {type: int, default: 2}
  Returns: int
  Skills:
  - sendresult{expression="<skill.var.param-base>*<skill.var.param-multiplier>"}

ShowRepairAmount:
  Skills:
  - skillresult{skill=RepairAmount;arg.base=20;into=repair}
  - |-
    message{m="Repair amount: <skill.var.repair>"} @self
```

When `ShowRepairAmount` runs, it asks `RepairAmount` to calculate with a base of `20`.
The multiplier defaults to `2`, so the answer is `40`. That answer is saved as `repair`
and the next line displays it.

| Part | What it means |
|------|---------------|
| `Parameters:` | Inputs the skill accepts. Here, `base` and `multiplier`. |
| `type: int` | A whole number. Use `decimal` for fractional numbers, `text` for words, or `boolean` for true/false. |
| `default: 2` | Use 2 when the caller leaves this input out. |
| `Returns: int` | This skill must give back a whole number. |
| `arg.base=20` | Pass 20 as the `base` input. |
| `<skill.var.param-base>` | Read that input inside the called skill. |
| `into=repair` | Save the answer in the skill variable `repair`. |
| `sendresult` | Send the answer back and stop the called skill. The calling skill continues. |

The older names `callfunction` (also `functioncall`) and `returnvalue` still work as
aliases for `skillresult` and `sendresult`. Existing scripts do not need changing.
The new names require a plugin build that includes these aliases.

## Passing existing values

Use `$variable` to pass a saved value to another skill:

```yaml
Skills:
- skillresult{skill=RepairAmount;arg.base=$requested;into=repair}
```

In StarScript value fields, `$requested` passes the value itself, including a whole list,
item or player. `<skill.var.requested>` also preserves the value when it fills the entire
field. Putting it inside a sentence produces text instead.

Input names should be lowercase. Inside the called skill, inputs are available as
`param-<name>` skill variables, in the `parameters` map, and through Mythic's text parameters.
`Parameters:` accepts the named entries shown above or a list of named definitions.
For optional inputs, limits and allowed choices, see [typed command arguments](Skills-CustomCommands#typed-arguments).

Define these skills in StarScript script files or a pack's `Scripts/` folder.
Adding `Parameters:` and `Returns:` to an ordinary Mythic `Skills/` definition is not enough.
A StarScript skill may also declare inputs without `Returns:` and be used through
`skill{s=NotifyRepair;amount=20}`. That validates the inputs before running the skill and
its conditions, using ordinary Mythic variable sharing and timing.

## If the skill cannot give an answer

After `skillresult`, `function_success` tells you whether it worked, and `function_error`
explains a failure. These variable names stay the same for both the new and old mechanics.
An invalid input, failed condition, cooldown, wrong result type or missing result can fail
the call. The answer variable is cleared on failure. The next caller line still runs,
so check success before using the answer:

```yaml
Skills:
- skillresult{skill=RepairAmount;arg.base=$requested;into=repair}
- message{m="Calculated <skill.var.repair>."} @self ?CompareValues{val1=<skill.var.function_success>;val2=true;op=EQUALS}
```

## Advanced behavior and limits

- The answer must be ready immediately. Returning skills cannot use delays, wait mechanics,
  nonzero delay/repeat/target intervals, or asynchronous execution. Use ordinary skills and
  callbacks for work that waits. A third-party mechanic cannot send an answer back later.
- The called skill keeps the caster, trigger and targets. It gets a copy of the caller's
  skill variables. Changes to those variables, including lists, stay inside the call;
  only the returned value is copied back.
- Changes to the world, inventories or persistent storage still take effect, even if the
  call later fails.
- `sendresult` ends the called skill. Lines after it do not run.
- `Returns: void` means no answer. The skill may finish normally or use `sendresult` without
  a value. The caller's answer variable is cleared.
- Nested skill names must be known when timing checks run. Nesting is limited to 32 calls.

## See Also

- [skillresult](Skills-Mechanics-callfunction)
- [sendresult](Skills-Mechanics-returnvalue)
- [Lists and named values](Skills-Mechanics-collection)
- [Workshop quote example](Examples-CommandFunctions)

## Inventory values and continuations

Use `inventory` in `Parameters:` or `Returns:` to pass a temporary [script inventory](Skills-Mechanics-scriptinventory) through a function. A YAML item list or text name is a different value type. See [iterateskill](Skills-Mechanics-iterateskill) and [awaitskill](Skills-Mechanics-awaitskill) for continuations. Returning functions require the body and continuation to be synchronous.
