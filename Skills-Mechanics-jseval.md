[Advanced Mechanics](Advanced-Mechanics) / [Java basics](Advanced-Java)

## Description
Evaluates an inline JavaScript snippet (GraalJS) against the current cast. Part of StarScript's
[Extension Scripting](Skills-extensions) reflection layer. **Premium only**. Compiled once per
skill line at load time, then re-invoked on every cast.


## Attributes
| Attribute | Aliases | Description                                                     | Default    |
|-----------|---------|-------------------------------------------------------------------|------------|
| js        |         | The JavaScript snippet body, wrapped as `function(ctx) { ... }`    | *required* |

Write the body of the snippet, not a surrounding `function` declaration. StarScript
provides `ctx` for the current execution. JavaScript runs inside GraalJS on the
server; browser APIs such as `document` are not part of this environment.

## The current cast: `ctx`

| Call | Value or action |
|------|-----------------|
| `ctx.caster()` | Casting Bukkit entity, or null if unavailable. |
| `ctx.targetEntity()` | This line's entity target, or null. |
| `ctx.targetLocation()` | This line's location target, or the entity target's current location; null if neither exists. |
| `ctx.origin()` | Cast origin as a Bukkit location. |
| `ctx.config()` | Access to this mechanic line's configuration. |
| `ctx.resolve(template)` | Resolve a Mythic placeholder template against the cast. |
| `ctx.variable(name)` | Read a skill variable through the context's string accessor. |
| `ctx.variable(name, value)` | Save a skill variable as text. |

Use bare names such as `total` with `ctx.variable`, and `<skill.var.total>` in
later messages. The context variable API stores text; it does not preserve a
JavaScript object as a native collection or Java receiver. Convert number strings
with `Number(...)` before arithmetic. Use `JSON.stringify` and collection `decode`
when deliberately passing structured JSON data back to YAML.


## Examples
```yaml
IgniteImmune:
  Skills:
  - 'jseval{js="ctx.caster().setFireTicks(0)"} ~onDamaged'
```
> Extinguishes the caster whenever they take damage.

Keep the targeter and trigger inside the YAML quotes, as above. The outer single
quotes belong to YAML; the double quotes around `js=` belong to Mythic's line
configuration. To put a JavaScript single quote inside the YAML string, double it.

## Example: calculate a price and save the answer

```yaml
CalculateJsPrice:
  Skills:
  - 'jseval{js="ctx.variable(''price'', Math.ceil(12.5 * 1.2))"}'
  - 'message{m="Final price: <skill.var.price>"} @self'
```

YAML turns `''price''` into `'price'`. The snippet multiplies `12.5` by `1.2`,
rounds up, and stores the text `15` in `price`. Merely writing `return 15` would
not save the number. There is no output `var=` attribute on this mechanic.

## Example: read a value and use several JavaScript statements

```yaml
ApplyJsDiscount:
  Skills:
  - 'jseval{js="ctx.variable(''base'', 40)"}'
  - 'jseval{js="const base = Number(ctx.variable(''base'')); ctx.variable(''discounted'', Math.max(0, base - 5));"}'
  - 'message{m="Discounted price: <skill.var.discounted>"} @self'
```

The second snippet reads `40` as text, converts it to a number, subtracts `5`,
and stores `35`. `base` is a local JavaScript variable for that snippet invocation;
`ctx.variable` is what makes the result available to later skill lines.

## Example: handle an optional entity target

```yaml
ExtinguishSelectedEntity:
  Skills:
  - 'jseval{js="const entity = ctx.targetEntity(); if (entity == null) return ''INVALID_TARGET''; entity.setFireTicks(0); return ''SUCCESS'';"} @self'
```

`@self` supplies the entity in this example. A location-only target would leave
`ctx.targetEntity()` null, so the snippet checks it before calling an entity API.
`ctx.caster()` and `ctx.targetEntity()` are separate choices; changing the targeter
does not change which entity `ctx.caster()` returns.

## Outcomes and errors

Returning `true` or completing without a return value reports success. Returning
`false` reports an error. You can return an outcome name such as `SUCCESS`,
`INVALID_TARGET`, `INVALID_CONFIG`, `CONDITION_FAILED` or `ERROR` as a string.
Other return values do not become saved skill results. Use `ctx.variable` for data.

The snippet is compiled when its skill line loads and executed for each cast.
Syntax errors are reported during compilation; exceptions during execution report
an error. Changes made before an exception are not undone. Check the console when
a snippet has no visible effect.

These snippets run synchronously. Keep loops bounded and avoid sleeps or blocking
network/file work. For reusable code spanning many lines, use a `.js` extension
file and [Extension Scripting](Skills-extensions) instead of a long quoted YAML line.


## Aliases
None.
