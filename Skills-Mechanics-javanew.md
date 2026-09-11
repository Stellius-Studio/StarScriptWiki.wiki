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
then left as a string. Escape a literal comma with `\,`. Overload resolution picks the most
specific constructor that matches the resolved argument types.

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


## Examples
```yaml
RollDice:
  Imports:
  - java.util.Random

  Skills:
  - javanew{class=Random;var=rng} ~onJoin
  - javainvoke{target=var.rng;method=nextInt;args=int:100;var=roll} ~onJoin
```
> Constructs a `java.util.Random` and stores it in the `rng` skill variable, then rolls a number
> from it with [javainvoke](Skills-Mechanics-javainvoke).


## Aliases
None.
