[Advanced Mechanics](Advanced-Mechanics) / [Java basics](Advanced-Java)

## Description
Constructs a Java object via reflection and stores it in a skill variable. Part of StarScript's
[Extension Scripting](Skills-extensions) reflection layer. **Premium only**.


## Attributes
| Attribute | Aliases | Description                                                        | Default    |
|-----------|---------|---------------------------------------------------------------------|------------|
| class     |         | Fully-qualified (or `Imports:`-aliased) class name to construct     | *required* |
| args      |         | Comma-separated constructor arguments (see below)                   | none       |
| var       |         | Skill variable to store the constructed object in                   | *required* |


## Argument syntax
Each `args=` entry is optionally prefixed `str:`/`int:`/`long:`/`double:`/`float:`/`bool:`, or
`null` for a real null argument; unprefixed values are guessed as int, then double, then boolean,
then left as a string. Escape a literal comma with `\,`. Constructor selection ranks
compatible argument conversions. Explicit prefixes choose the input type, but do not
force an exact constructor signature. See [method selection](Advanced-Java#method-selection-and-conversion).

Use `var:NAME` (or `var:skill.NAME`) to pass an existing skill variable as its actual
Java value, including players, locations, item stacks, collections and returned objects.
The reference name is literal. A missing variable fails the mechanic; use `null` when
an intentional null argument is needed. Objects keep their identity, so a Java method
can mutate a referenced object. Use `str:var:NAME` for the literal text `var:NAME`.

Use `enum:CONSTANT` when the receiving parameter is an enum. The parameter supplies
the enum class, and the constant name is case-sensitive. For example, `enum:CLEAR`
selects `WeatherType.CLEAR` for `Player.setPlayerWeather`. Invalid constants fail without
calling the method. Scalar and enum tokens accept placeholders; placeholders are not
reinterpreted as variable references.

The same argument rules apply to `javainvoke`, `javafield` writes and `javacheck`.

```yaml
Skills:
- javanew{class=java.util.ArrayList;var=entries}
- javainvoke{target=var.entries;method=add;args=str:first}
- javanew{class=java.util.ArrayList;args=var:entries;var=copy}
- javainvoke{target=caster;method=setPlayerWeather;args=enum:CLEAR}
```

This argument-syntax excerpt requires a player caster for its weather call.
The complete list examples below can use any entity caster.


## Example: construct a list and use it
```yaml
CreateJavaList:
  Skills:
  - javanew{class=java.util.ArrayList;var=entries}
  - javainvoke{target=var.entries;method=add;args=str:apple}
  - javainvoke{target=var.entries;method=add;args=str:bread}
  - javainvoke{target=var.entries;method=get;args=int:0;var=first}
  - |-
    message{m="First entry: <skill.var.first>"} @self
```

With no `args`, StarScript chooses a compatible constructor with no parameters.
The new list starts empty. Later lines add two strings and retrieve `apple` at
index `0`. Constructing an `ArrayList` with `args=int:10` sets its initial capacity;
it does not create ten entries. Use [collection](Skills-Mechanics-collection) for
ordinary YAML list operations.

## Example: pass an existing object to a constructor

```yaml
CopyJavaList:
  Skills:
  - javanew{class=java.util.ArrayList;var=original}
  - javainvoke{target=var.original;method=add;args=str:apple}
  - javanew{class=java.util.ArrayList;args=var:original;var=copy}
  - javainvoke{target=var.copy;method=add;args=str:bread}
  - javainvoke{target=var.original;method=size;var=original_count}
  - javainvoke{target=var.copy;method=size;var=copy_count}
  - |-
    message{m="Original: <skill.var.original_count>. Copy: <skill.var.copy_count>."} @self
```

The `ArrayList(Collection)` constructor receives the original list object through
`var:original`. It creates another list containing the same entries. Adding bread
to the new list leaves the original count at `1`; the copy has `2`. This Java
constructor makes a shallow copy: if the entries were mutable objects, both lists
would still refer to those same entry objects.

## Example: construct a builder with starting text

```yaml
BuildGreeting:
  Imports:
  - java.lang.StringBuilder as GreetingBuilder
  Skills:
  - javanew{class=GreetingBuilder;args=str:Welcome;var=builder}
  - |-
    javainvoke{target=var.builder;method=append;args=str: to the server!}
  - javainvoke{target=var.builder;method=toString;var=greeting}
  - message{m="<skill.var.greeting>"} @self
```

The constructor starts with `Welcome`. `append` changes that builder, and
`toString` returns `Welcome to the server!` for display. The space after `str:`
is part of the second string. Imports only shorten class names; they are global
across scripts and do not load missing libraries.

## What can be constructed

Use a concrete class with an accessible constructor. Interfaces, abstract classes
and enums cannot be constructed this way. Many Bukkit objects are owned by the
server: obtain a player, world or inventory through the appropriate API rather
than trying to create its implementation class.

Each successful execution constructs a new object and replaces the named skill
variable. The object is not automatically saved for the next cast. Missing classes,
bad arguments, inaccessible constructors and constructor exceptions fail the call;
the previous destination may remain. See [Java troubleshooting](Advanced-Java#diagnosing-a-failed-call).


## Aliases
None.
