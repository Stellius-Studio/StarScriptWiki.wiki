# Java basics and argument syntax

[Advanced Mechanics](Advanced-Mechanics) / Java

The Java mechanics call code that is already available to the server. This is called
**reflection**: StarScript looks up a class and member by name, converts the supplied
arguments, and makes the call. These mechanics require **Premium**.

Code called this way must exist on the running platform. A Paper-only class or method does not
become available on Spigot because StarScript has its own Spigot adapters. Prefer shared Bukkit
APIs for portable scripts, or provide your own platform-specific calls. See
[Paper and Spigot](Paper-and-Spigot#other-mechanic-details).

## Classes, objects, methods and fields

| Term | Meaning | Example |
|------|---------|---------|
| Class | The Java type that defines what an object can do. | `java.util.ArrayList` |
| Object or instance | One actual value of that type. | A particular list stored as `entries`. |
| Constructor | Creates a new object. | `javanew{class=java.util.ArrayList;var=entries}` |
| Method | An action or query. | `add` changes a list; `size` returns its count. |
| Static method | Belongs to the class and needs no existing object. | `java.lang.System.currentTimeMillis()` |
| Field | A stored member, rather than a method call. | `java.lang.Integer.MAX_VALUE` |

For a method written in Java as `object.method(argument)`, use
`javainvoke{target=var.object;method=method;args=...}`. For a static method, use
`class=the.full.ClassName` instead of `target=`. Do not put parentheses after `method=`.

## Follow one object through a script

```yaml
JavaListDemo:
  Skills:
  - javanew{class=java.util.ArrayList;var=entries}
  - javainvoke{target=var.entries;method=add;args=str:apple}
  - javainvoke{target=var.entries;method=add;args=str:bread}
  - javainvoke{target=var.entries;method=size;var=count}
  - 'message{m="The Java list contains <skill.var.count> entries."} @self'
```

The first line constructs an empty list. Both `add` calls use that same object and
change it directly. `size` gives back `2`, which is saved as `count`. No new list is
created by `size`. For ordinary list processing, the [collection mechanic](Skills-Mechanics-collection)
provides simpler operations and copies values when reading and writing them.

## Selecting the receiver

| `target=` value | Object used by `javainvoke` or `javafield` |
|----------------|-------------------------------------------|
| `caster` | The Bukkit entity casting the skill. |
| `target` | The entity or location supplied by this mechanic's targeter. |
| `origin` | The current cast origin as a Bukkit `Location`. |
| `var.NAME` | The object already stored in skill variable `NAME`. |

`target=target` needs a targeter, for example
`javainvoke{target=target;method=setFireTicks;args=int:0} @self`.
`target=caster` always uses the caster, even when another targeter is present.
`target=trigger` is not a supported receiver name; use `target=target` with `@trigger`.
Player-only methods need a player receiver. A location target cannot receive entity methods.

## Argument syntax

`args=` is an ordered, comma-separated list. A method with no arguments should omit it.
The same tokens work for constructors, method calls, `javacheck` arguments, and the
single `value=` token of a field write.

| Token | Meaning |
|-------|---------|
| `str:hello` | Java string, even when the text looks numeric or boolean. |
| `int:12` | 32-bit whole number. |
| `long:9223372036854775807` | 64-bit whole number. Use for exact large integers. |
| `double:1.5` | Double-precision number. |
| `float:1.5` | Single-precision number. |
| `bool:true`, `bool:false` | Boolean. Spell these values explicitly. |
| `null` | Actual Java null; only valid for a reference parameter. |
| `enum:CLEAR` | Constant named `CLEAR` from the receiving parameter's enum type. |
| `var:item` or `var:skill.item` | The actual value stored in skill variable `item`. |

An unprefixed token is tried as `int`, then `double`, then boolean, then text.
Large unprefixed integers can therefore become floating-point values. Use `long:`
for timestamps and other exact 64-bit values.

Scalar and enum tokens accept placeholders, for example `int:<skill.var.amount>`.
Variable reference names are literal: `var:item` looks up `item`, while
`str:var:item` passes the text `var:item`. Placeholder output is not reinterpreted
as an object reference. A missing `var:` variable fails the call; use `null` for an
intentional null argument. Enum names are case-sensitive.

### Four similar-looking forms

| Form | Purpose |
|------|---------|
| `var=answer` | Save the Java return value. |
| `target=var.answer` | Call a method on that saved value. |
| `args=var:answer` | Pass that saved value to another Java call. |
| `<skill.var.answer>` | Insert a readable representation in text. |

Collections and functions use `$answer` in their own value fields. Java argument
fields use `var:answer` instead. An object's displayed text is not the object itself.

### Commas and YAML quoting

Escape a literal argument comma with `\,`. Use YAML single quotes around the whole
skill line to preserve the backslash, especially when the line also contains spaces
or a colon followed by a space:

```yaml
CommaExample:
  Skills:
  - javanew{class=java.lang.StringBuilder;var=text}
  - 'javainvoke{target=var.text;method=append;args=str:Hello\, finder17!}'
  - javainvoke{target=var.text;method=toString;var=greeting}
  - 'message{m="<skill.var.greeting>"} @self'
```

This appends one string, `Hello, finder17!`. Quotes around text inside `args=` are
not a replacement for escaping an argument comma.

## Imports and class visibility

```yaml
ImportedListDemo:
  Imports:
  - java.util.ArrayList as DemoList
  Skills:
  - javanew{class=DemoList;var=entries}
```

An import is a name shortcut. It does not install a library or make an unavailable
plugin class visible. Fully qualified class names work without imports. Imports are
global across loaded scripts, and the first mapping wins when aliases conflict;
use distinctive aliases or full names. Class, method and field names are case-sensitive.

## Method selection and conversion

Java can have several methods with the same name and different parameters. These are
**overloads**. StarScript considers candidates with the same number of parameters as
your argument tokens and ranks the conversions it can make. This is runtime matching,
not the Java compiler's overload selection. Equally ranked candidates are not reported
as an ambiguity error, so avoid calls that depend on a tie being resolved a certain way.

Explicit prefixes control the input values, but do not force an exact Java signature.
Numeric conversions can narrow values as well as widen them, so a conversion can lose
fractions or overflow a smaller number type. Prefer an API with an unambiguous signature
when several numeric overloads could produce different results.

Java varargs are not automatically assembled from any number of YAML tokens. A declared
array parameter still needs a compatible array object as one argument. A collection is
not automatically converted into a Java array.

## Returned values and object lifetime

Strings and numbers become readable skill variables. Java `long` results retain all
64 bits. Booleans and characters are stored as text; pass a saved boolean back to Java
with `bool:<skill.var.flag>` when the parameter expects a boolean. Other returned
objects are stored as objects and can be used with `target=var.NAME` or `args=var:NAME`.

A Java null result, including a `void` method result saved with `var=`, becomes the
text `null`. It is not a reusable null object. Omit `var=` for a method that only
performs an action. Use the literal argument `null` when an API needs real null.

Reflection references can mutate the same object. Collections copy lists, maps,
items and locations during their value operations, but Java reflection does not
provide that copying behavior. These variables are execution-local, not automatically
saved for another cast or a server restart.

## Diagnosing a failed call

| Symptom | What to check |
|---------|---------------|
| Class not found | Full class name, import conflicts, installed dependency and classloader visibility. |
| Target resolved to null | Receiver name, targeter, and the earlier line that should create the object. |
| No method or matching candidate | Spelling, argument count, input types and the candidate signatures in the log. |
| Member is not accessible | Use a public API supported by that class. Private access may be blocked. |
| Invocation failed | The Java method may have thrown an exception, such as an invalid index. Read the logged cause. |
| An old result appears | A failed reflection call may leave the previous destination value intact. |

The reflection mechanics do not set a shared `java_success` variable. They report
Mythic skill results and log many lookup/invocation failures; do not treat a saved
value as proof that a later call succeeded. Java/world changes made before an error
are not rolled back. These mechanics run synchronously: keep calls short and avoid
blocking work in a server tick.
