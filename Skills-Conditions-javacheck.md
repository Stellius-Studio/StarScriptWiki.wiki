[Advanced Mechanics](Advanced-Mechanics) / [Java basics](Advanced-Java)

## Description
Evaluates a static Java method or field via reflection and compares it against an expected value.
Part of StarScript's [Extension Scripting](Skills-extensions) reflection layer. **Premium
only**.


## Attributes
| Attribute | Aliases | Description                                                  | Default    |
|-----------|---------|-----------------------------------------------------------------|------------|
| class     |         | Fully-qualified (or `Imports:`-aliased) class name               | *required* |
| method    |         | Static method to call (mutually exclusive with `field=`)         | none       |
| field     |         | Static field to read (mutually exclusive with `method=`)          | none       |
| args      |         | Comma-separated arguments for `method=` (same syntax as [javanew](Skills-Mechanics-javanew)) | none |
| expect    |         | Literal to compare the result against                           | `true`     |

Exactly one of `method=`/`field=` should be given.


## Example: check a static boolean result
```yaml
CheckJavaBoolean:
  Conditions:
  - javacheck{class=java.lang.Boolean;method=parseBoolean;args=str:true} true
  Skills:
  - 'message{m="The Java condition passed."} @self'
```

`Boolean.parseBoolean("true")` returns true. With no `expect`, the expected value
defaults to `true`, so the condition passes. The trailing `true` is Mythic's
condition action; it is separate from `expect=` inside the Java check.

## Example: compare a number returned by Java

```yaml
CheckParsedNumber:
  Conditions:
  - javacheck{class=java.lang.Integer;method=parseInt;args=str:12;expect=12} true
  Skills:
  - 'message{m="The parsed number is 12."} @self'
```

`args=str:12` passes text to `Integer.parseInt(String)`. The Java method returns
the integer `12`, which the condition compares to the expected text `12`.
`expect=12.0` would fail: this comparison is not numeric range testing.

## Example: check a static field

```yaml
CheckIntegerLimit:
  Conditions:
  - javacheck{class=java.lang.Integer;field=MAX_VALUE;expect=2147483647} true
  Skills:
  - 'message{m="The Java integer limit matches."} @self'
```

Field mode reads the static field directly and takes no arguments. Use either
`field=` or `method=`, not both.

## How comparisons work

The Java result is converted with `String.valueOf` and compared to the resolved
`expect` value without regard to letter case. This means `true` and `TRUE` match,
while `12` and `12.0` do not. `expect` is plain expected text, not a typed argument:
write `expect=12`, not `expect=int:12`. Java null compares as the text `null`.

Both `args` and `expect` may use placeholders. Variables needed by a skill-level
`Conditions:` block must exist before that skill is called; its `Skills:` lines
have not run yet. To compare against a value, use `expect=<skill.var.expected>`.

Only static members are supported. There is no `target=` mode. For instance queries,
use [javainvoke](Skills-Mechanics-javainvoke) to save the result, then apply an
ordinary variable condition to a later line or called skill.

## Failure behavior

An unavailable Premium gate, missing class/member, incompatible argument,
inaccessible member or exception makes the condition false. A false check can
therefore mean either a mismatch or a failed Java lookup/call. Inspect the console
and the member signature when diagnosing it. This condition saves no result variable.

The selected method really runs each time the condition is evaluated. Use query
methods here; a method with side effects could change the server even when its
returned value does not match `expect`.


## Aliases
None.

## Dynamic arguments

`args` uses the [shared argument syntax](Skills-Mechanics-javanew#argument-syntax), including
`var:NAME` objects, `enum:CONSTANT` and placeholders. `expect` also accepts placeholders.
Only static members are accepted. Argument types are resolved on each check, so changing
a variable's type does not reuse an incompatible method. Invalid arguments return false.
