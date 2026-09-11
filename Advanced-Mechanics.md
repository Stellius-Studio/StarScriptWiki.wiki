# Advanced Mechanics

Use these pages when a script needs to work with a group of values, call a Java API,
or run a short piece of JavaScript. Each guide starts with a small example and then
explains the details needed to build larger scripts.

## Choose a guide

| Page | Use it when you want to... |
|------|---------------------------|
| [Collections: lists and named values](Skills-Mechanics-collection) | Keep, edit, sort and read several values together. |
| [Collection callbacks and worked examples](Advanced-Collections) | Filter records, calculate totals, run a skill for each entry and carry data as JSON. |
| [Java basics and argument syntax](Advanced-Java) | Understand classes, objects, arguments, imports and saved Java values. |
| [javainvoke: call a Java method](Skills-Mechanics-javainvoke) | Ask an existing object to do something, or call a static utility method. |
| [javanew: create a Java object](Skills-Mechanics-javanew) | Construct an object and save it for later lines in the same execution. |
| [javafield: read or write a field](Skills-Mechanics-javafield) | Access an actual Java field, such as a constant. |
| [javacheck: test a Java result](Skills-Conditions-javacheck) | Use a static Java method or field as a condition. |
| [jseval: inline JavaScript](Skills-Mechanics-jseval) | Combine calculations and Java calls in a short snippet. |

The Java reflection tools and `jseval` require **Premium**. `collection` does not use
that Premium reflection gate. You do not need to learn Java to use collections.
`javacheck` is a condition, so it belongs in `Conditions:` or a condition expression,
even though its guide lives with the Java mechanics.

## Where examples go

Save named examples in a StarScript YAML file under `plugins/StarScript/scripts/`,
or in a MythicMobs pack's `Scripts/` folder. Examples with `Parameters:` or `Returns:`
must be loaded by StarScript. See [Pack Scripts](Skills-PackScripts).

Examples without a trigger are reusable skills. Call them from another skill using
`skill{s=ExampleName}`. To try a player-facing example when a player joins, add a
small caller in the same file:

```yaml
AdvancedDemoOnJoin:
  Skills:
  - skill{s=ListPrices} @self ~onJoin
```

`ListPrices` is defined on the [collections page](Skills-Mechanics-collection).
Keep the steps of an example together in that called skill: a variable made in one
execution is not automatically available to a separate later execution.

Use `/ss validate` to check scripts, reload them, then test the particular trigger and
target on your server. Reflection still resolves the actual Java members at runtime;
validation alone cannot prove that an API call will succeed.

## Related guides

- [Skills that give back a result](Skills-Functions) explains the functions used by collection callbacks.
- [Extension Scripting](Skills-extensions) covers reusable Java and JavaScript files that register new mechanics, conditions and targeters.
- [Mechanics](Skills-Mechanics), [Conditions](Skills-Conditions) and [Targeters](Skills-Targeters) contain the regular reference catalogs.
