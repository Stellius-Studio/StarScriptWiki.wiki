[Advanced Mechanics](Advanced-Mechanics) / [Java basics](Advanced-Java)

## Description
Calls a Java method via reflection, optionally storing the return value in a skill variable. Part
of StarScript's reflection layer. **Premium only**. The mechanic name is `javainvoke`;
`invoke` is not an alias.

Use it to query an object, change it, or call a utility method provided by Java or
the server API. You do not need a separate Java source file for these calls.


## Attributes
| Attribute | Aliases | Description                                                                    | Default    |
|-----------|---------|---------------------------------------------------------------------------------|------------|
| class     |         | Fully-qualified (or `Imports:`-aliased) class name: calls a **static** method   | none       |
| target    |         | `caster`, `target`, `origin`, or `var.NAME`: calls an **instance** method on it | none       |
| method    |         | Method name to call                                                              | *required* |
| args      |         | Comma-separated method arguments (same syntax as [javanew](Skills-Mechanics-javanew)) | none |
| var       |         | Skill variable to store the return value in                                     | none       |

Exactly one of `class=`/`target=` should be given.

Arguments support `var:NAME` for actual skill-variable objects and `enum:CONSTANT` for
explicit enum parameters. See [argument syntax](Skills-Mechanics-javanew#argument-syntax).
A reflected Java `long` is stored as a native 64-bit Mythic variable, preserving timestamps
and values through `Long.MAX_VALUE`. Pass it onwards with `args=var:NAME` or an explicit
`long:` token. Converting it to `double` or using floating-point math can still lose precision.


## Example: call a static method
```yaml
ReadServerTime:
  Skills:
  - javainvoke{class=java.lang.System;method=currentTimeMillis;var=now}
  - |-
    message{m="Current timestamp in milliseconds: <skill.var.now>"} @self
```

`currentTimeMillis` belongs to the class, so this uses `class=`. It takes no
arguments. The returned `long` is stored in `now`. This is a timestamp in
milliseconds, not a number of Minecraft ticks.

## Example: call an entity method

```yaml
ExtinguishOnDamage:
  Skills:
  - javainvoke{target=caster;method=setFireTicks;args=int:0} ~onDamaged
```

This runs `setFireTicks(0)` on the damaged caster. The method changes the entity
and returns no answer, so there is no `var=`. To act on a selected target instead,
use `target=target` and provide a targeter, such as `@self` or `@trigger`.

## Example: use a returned object in the next call

```yaml
ReadCasterWorld:
  Skills:
  - javainvoke{target=caster;method=getWorld;var=world}
  - javainvoke{target=var.world;method=getName;var=world_name}
  - message{m="You are in <skill.var.world_name>."} @self
```

`getWorld` gives back a Bukkit `World`, not its name. The second line calls
`getName` on that saved world and gets the string to display. This is how to
translate a Java chain such as `caster.getWorld().getName()` into skill lines.
The caster must be an entity; a console-only context cannot supply this receiver.

## Example: modify a copy of a location

```yaml
ReadPointAboveCaster:
  Skills:
  - javainvoke{target=caster;method=getLocation;var=position}
  - javainvoke{target=var.position;method=clone;var=above}
  - javainvoke{target=var.above;method=add;args=double:0,double:3,double:0}
  - javainvoke{target=var.position;method=getY;var=original_y}
  - javainvoke{target=var.above;method=getY;var=above_y}
  - |-
    message{m="Original Y: <skill.var.original_y>. Point above: <skill.var.above_y>."} @self
```

`Location.add` changes the location object itself. Cloning it first keeps
`position` intact while `above` ends up three blocks higher. Changing a location
object does not teleport the player. An API that accepts a location object would
receive this value with `args=var:above`.

## Example: pass an enum to a player method

```yaml
PersonalClearWeather:
  Skills:
  - javainvoke{target=target;method=setPlayerWeather;args=enum:CLEAR} @self ~onJoin
```

The joining player receives personal clear weather. `enum:CLEAR` is resolved
against the method's `WeatherType` parameter. This is a player API; it will fail
on a mob receiver. To restore the player's normal world weather, call
`resetPlayerWeather` on the same player without arguments.

## Return values and failures

`var=` saves an answer; it does not make a copy of every Java object. A returned
object can be reused or mutated by later Java calls. An omitted `var=` discards
the return value but still performs the method's action.

Null and `void` returns saved with `var=` become the string `null`. A failed call
may preserve a previous destination value. Check the console for the failed
lookup or invocation before relying on an answer. Read [returned values and
object lifetime](Advanced-Java#returned-values-and-object-lifetime) and
[method selection](Advanced-Java#method-selection-and-conversion) for the full rules.


## Aliases
None.

## See Also

- [javanew](Skills-Mechanics-javanew): create the object to call.
- [javafield](Skills-Mechanics-javafield): access a field rather than a method.
- [Java arguments and troubleshooting](Advanced-Java).
