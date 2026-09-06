## Introduction

StarScript metaskills can declare typed `Parameters:` and a `Returns:` type. They still
execute through Mythic's skill engine, with its mechanics, conditions and targeters.

```yaml
RepairAmount:
  Parameters:
    base: {type: int, min: 1, max: 100}
    multiplier: {type: decimal, default: 2}
  Returns: int
  Skills:
  - 'returnvalue{expression="<skill.var.param-base>*<skill.var.param-multiplier>"}'
```

```yaml
Skills:
- callfunction{skill=RepairAmount;arg.base=20;var=repair}
- 'message{m="Repair amount: <skill.var.repair>"} @self'
```

## Parameters

`Parameters:` accepts a map as above, or a list of named definitions. Types, defaults,
`optional`, `min`, `max` and `choices` follow [typed command arguments](Skills-CustomCommands#typed-arguments).
Use lowercase names consistently. Converted inputs are available in `param-<name>` skill
variables and the native `parameters` map, plus Mythic's text parameter system.

`$param-base` or an exact `<skill.var.param-base>` in StarScript value fields preserves
the underlying datatype. Interpolation into a larger string produces text.

A script can declare `Parameters:` without `Returns:`. Mythic callers can invoke it with
`skill{s=NotifyRepair;amount=20}`. Inputs are validated before the body, and conditions
see converted parameters. These native calls keep Mythic's variable sharing and timing;
they do not capture return values.

Declare contracts in StarScript script files, including pack `Scripts/` folders.
Adding these fields to an ordinary Mythic `Skills/` definition does not turn it into a
StarScript function.

## Returning values

`callfunction` requires `Returns:`. It retains caster, trigger and targets, copies the
caller's skill variables, binds inputs, and executes synchronously. `returnvalue` converts
the result and ends that call. The caller continues; later function lines do not execute.

Local variable and collection changes stay inside the call. The returned value is copied
back. World, inventory and persistent-storage changes are real side effects, not rolled back.
`Returns: void` can finish normally or use `returnvalue` without a value.

Returning functions cannot wait or schedule their return. Timing checks reject `delay`,
wait mechanics, nonzero delay/repeat/target intervals, and asynchronous bodies. Named nested
calls must resolve statically for timing checks. Third-party mechanics' internal scheduled
work cannot provide a later return. Use ordinary skills and callbacks for work that waits.
Function nesting is limited to 32 calls.

## Failure handling

`callfunction` sets `function_success` and `function_error`. Invalid inputs, blocked execution,
an incorrect return type or a missing synchronous return fail the call. The destination is
cleared on failure or a void return. The caller continues; gate dependent actions when needed.

```yaml
Skills:
- callfunction{skill=RepairAmount;arg.base=$requested;var=repair}
- 'message{m="Calculated <skill.var.repair>."} @self ?CompareValues{val1=<skill.var.function_success>;val2=true;op=EQUALS}'
```

## See Also

- [callfunction](Skills-Mechanics-callfunction)
- [returnvalue](Skills-Mechanics-returnvalue)
- [Collection operations](Skills-Mechanics-collection)
- [Complete example](Examples-CommandFunctions)
