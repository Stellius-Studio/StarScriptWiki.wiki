## Introduction
Boolean-expression conditions with `caster()`/`target()`/`trigger()` scope-switching. Combine
several real MythicMobs conditions (core, MythicCrucible, MythicEnchants, MythicRPG, or any other
addon's) into one expression, with each part optionally evaluated against a different subject.

**Requires MythicMobs Premium.** Without it, `?compound{...}` and every named compound condition
always evaluate to `false` (fail-closed), with a one-time warning logged.

Two forms: inline (no setup, write the expression directly on a skill line) and named (define
once in `scripts/conditions/*.yml`, reuse by name with per-invocation arguments).


## Inline: `?compound{...}`
```yaml
Skills:
- message{m="<red>You're in trouble!"} @trigger ?compound{(caster(healthpercent{p=<50} && incombat) && target(isplayer) && trigger(damageCause{cause=ENTITY_ATTACK}))}
```

Works exactly like any other inline `?condition{...}`: on a skill line, or inside a
`Conditions:`/`TargetConditions:`/`TriggerConditions:` block. Usable from ANY MythicMobs config
(mob files, other addons' skill lines), not just StarScript scripts.

### Grammar
```
expression := orExpr
orExpr      := xorExpr ( '||' xorExpr )*
xorExpr     := andExpr ( '^^' andExpr )*
andExpr     := unary ( '&&' unary )*
unary       := '!' unary | primary
primary     := scopeCall | '(' expression ')' | leaf
scopeCall   := ('caster' | 'target' | 'trigger') '(' expression ')'
leaf        := any real MythicMobs condition line, e.g. healthpercent{p=<50}, isplayer, !incombat
```

- `&&` (AND) and `||` (OR) are MythicMobs' own native composite-condition symbols. `!` (NOT) and
  parens for grouping are standard. `^^` (XOR, true iff an odd number of its operands are true)
  is a **compound-condition-only extension** with no equivalent in MM's own native
  composite-condition syntax, but it works everywhere `?compound{...}`/named compound conditions
  work (any MM config, any addon), not just inside StarScript scripts, since resolving these
  conditions is a global MythicMobs event, not something scoped to StarScript's own script
  execution.
- Precedence, tightest to loosest: `!`, then `&&`, then `^^`, then `||`.
- A leaf is any real condition, resolved through MythicMobs' own condition system, so it can be
  a core MythicMobs condition, or one from MythicCrucible/MythicEnchants/MythicRPG/any other
  addon. Nothing about leaf syntax is StarScript-specific.
- `caster(...)` / `target(...)` / `trigger(...)` set the evaluated subject for everything inside
  their parens (including nested groups). `caster(a && (b || c))` evaluates `a`, `b`, AND `c` all
  against the caster, not just `a`.
- A leaf/group with no enclosing scope call defaults to **caster**, matching MythicMobs' own
  default for a plain `Conditions:` entry.
- Use `TargetConditions:` when `target(...)` must inspect the selected entity or block location.
  A plain inline `?condition` runs as a caster condition before that line's targeter is applied.
  Entity-only conditions do not match a block location.

For example, this checks the block above the clicked decorated pot:

```yaml
CheckPotLid:
  Skills:
  - skill{s=SolidPotLid} @origin{y=1} ~onInteract{action=RIGHT_CLICK_BLOCK;block=DECORATED_POT}

SolidPotLid:
  TargetConditions:
  - compound{target(isblocksolid && !blockType{types=COBWEB})} true
  Skills:
  - cancelEvent @self
```

Compound leaves are prepared during loading so the first interaction does not have to load
its custom conditions. Reloading also refreshes the resolved condition cache.


## Named: `scripts/conditions/*.yml`
Define once, reuse anywhere with different arguments:

```yaml
# scripts/conditions/MyConditions.yml
LowHealthPlayerAttack: "caster(healthpercent{p=<<arg1>} && incombat) && target(isplayer) && trigger(damageCause{cause=<arg2>})"
```

```yaml
# any script or mob config
Skills:
- message{m="<red>Watch out!"} @trigger ?LowHealthPlayerAttack{arg1=50;arg2=ENTITY_ATTACK}
```

- Each top-level key in a `scripts/conditions/*.yml` file is a condition name; its value is
  EITHER a flat string (the raw expression, same grammar as the inline form) OR a block/section
  using the shorthand below.
- `<arg1>`, `<arg2>`, ... `<argN>`: any number of placeholder tokens, substituted from the
  invocation's own `{arg1=...;arg2=...}` config. Only the placeholders actually present in the
  expression need matching arguments.
- Once defined, `?name{...}` resolves as a real MythicMobs condition anywhere: any mob config,
  any addon's skill lines, not just StarScript scripts, exactly like the inline form.
- Reload picks up changes: `/starscript reload`.

### Block-style shorthand
For the common case of ANDing/ORing/XORing a per-subject expression, a `caster:`/`target:`/
`trigger:` block skips writing `caster(...)` wrapping yourself:

```yaml
# scripts/conditions/Combat.yml
LowHealthPlayerAttack:
  caster: "healthpercent{p=<<arg1>} && incombat"
  target: "isplayer"
  trigger: "damageCause{cause=<arg2>}"
  operation: "&&"
```

is equivalent to the flat form
`caster(healthpercent{p=<arg1>} && incombat) && target(isplayer) && trigger(damageCause{cause=<arg2>})`.

- Any of `caster:`, `target:`, `trigger:` may be omitted; at least one must be present. Each
  key's value is a plain (unscoped) expression, evaluated in that scope.
- `operation:` combines every key present: `"&&"` (default if omitted), `"||"`, or the
  compound-condition-only `"^^"` (XOR). It applies uniformly across every key in the block; for
  anything needing per-pair operators or nested scope calls, use the flat expression-string form
  instead.


## Examples
```yaml
# Simple negation and OR.
Skills:
- message{m="Not a player, or low health"} @trigger ?compound{(!isplayer || caster(healthpercent{p=<20}))}
```

```yaml
# XOR - true iff exactly one side is true (StarScript extension, not native MythicMobs syntax).
Skills:
- message{m="Exactly one condition matched"} @trigger ?compound{(isplayer ^^ incombat)}
```

```yaml
# scripts/conditions/Combat.yml - named, reusable across many mobs with different thresholds.
IsLowHealthInCombat: "caster(healthpercent{p=<<arg1>}) && caster(incombat)"
```
```yaml
# invoked from a mob's own Conditions: block, no StarScript script involved at all
Conditions:
- 'IsLowHealthInCombat{arg1=30}'
```

```yaml
# Same idea, block-style shorthand - caster:/target:/trigger: keys instead of writing caster(...) yourself.
# scripts/conditions/Combat.yml
IsLowHealthInCombat:
  caster: "healthpercent{p=<<arg1>} && incombat"
```


## See Also
- [Compound Triggers](Skills-CompoundTriggers): the equivalent system for combining triggers (ANY/ALL/ORDERED/SIMULTANEOUS), a different concept from combining conditions.
- [Conditions](Skills-Conditions): StarScript's other condition additions.
