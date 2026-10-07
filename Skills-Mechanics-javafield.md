[Advanced Mechanics](Advanced-Mechanics) / [Java basics](Advanced-Java)

## Description
Reads or writes a Java field via reflection. Part of StarScript's
[Extension Scripting](Skills-extensions) reflection layer. **Premium only**.


## Attributes
| Attribute | Aliases | Description                                                                    | Default    |
|-----------|---------|---------------------------------------------------------------------------------|------------|
| class     |         | Fully-qualified (or `Imports:`-aliased) class name: reads/writes a **static** field | none  |
| target    |         | `caster`, `target`, `origin`, or `var.NAME`: reads/writes an **instance** field on it | none |
| field     |         | Field name                                                                       | *required* |
| var       |         | Read mode: skill variable to store the field's value in                        | none       |
| value     |         | Write mode: value to set the field to (same syntax as [javanew](Skills-Mechanics-javanew)'s args) | none |

Exactly one of `class=`/`target=`, and exactly one of `var=`/`value=`, should be given.

A field is an actual member declared by a Java class. A property exposed through
`getHealth()` or `setHealth(...)` is accessed with [javainvoke](Skills-Mechanics-javainvoke),
not by assuming a field called `health` exists.


## Examples
```yaml
ReadMaxInt:
  Skills:
  - javafield{class=java.lang.Integer;field=MAX_VALUE;var=max}
  - |-
    message{m="Largest Java int: <skill.var.max>"} @self
```
> Reads the static field `Integer.MAX_VALUE` into the `max` skill variable.

The displayed value is `2147483647`. This is a constant belonging to the class,
so no instance needs to be created. Constants declared `final` should be read,
not used as field-write destinations.

## Example: read and change an instance field

```yaml
EditJavaPoint:
  Skills:
  - javanew{class=java.awt.Point;args=int:2,int:4;var=point}
  - javafield{target=var.point;field=x;var=before}
  - javafield{target=var.point;field=x;value=int:8}
  - javafield{target=var.point;field=x;var=after}
  - javafield{target=var.point;field=y;var=unchanged_y}
  - message{m="X changed from <skill.var.before> to <skill.var.after>; Y is <skill.var.unchanged_y>."} @self
```

This small Java example uses `Point`, which has public integer fields `x` and `y`.
It changes `x` from `2` to `8`; `y` remains `4`. It does not change a Minecraft
location. `java.awt.Point` requires a Java runtime containing the `java.desktop`
module, though this example opens no window and works in headless mode.

The write changes the object stored as `point`. `var=after` is a separate read
that saves the new number. To use a saved number in a write, use
`value=var:after`; to pass a literal string, use `value=str:...`.


## Aliases
None.

## Typed writes

`value=var:NAME` assigns an existing object or scalar variable. `value=enum:CONSTANT`
selects a constant of the field's enum type. Missing variables and incompatible values
fail without changing the field. Reads preserve Java `long` values as 64-bit variables.
See [argument syntax](Skills-Mechanics-javanew#argument-syntax).

Numeric conversions follow the shared Java conversion rules and can narrow values;
choose a value appropriate for the field type. An enum field accepts
`value=enum:CONSTANT`, with the enum type supplied by the field itself.

## Access and failures

Prefer public API fields. Private members may be inaccessible under the Java module
rules, and internal implementation fields can change between server versions. A
static write affects shared class state; an instance write affects the selected object.
The mechanic does not undo successful writes if a later line fails.

Missing fields, incompatible values and inaccessible members fail the mechanic.
A failed read may leave an older value in its destination. Java null reads are stored
as the text `null`. See [Java troubleshooting](Advanced-Java#diagnosing-a-failed-call).

## See Also

- [javainvoke](Skills-Mechanics-javainvoke): getters, setters and other methods.
- [javacheck](Skills-Conditions-javacheck): compare a static field as a condition.
