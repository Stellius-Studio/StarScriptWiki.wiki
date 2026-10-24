## Description

Applies or overwrites a MythicEnchants/vanilla enchantment on the caster's or
targeted living entity's selected equipment item. `enchant=` and `level=` resolve
placeholders for each execution. A level of zero or less retains the provider's
existing enchant-removal behavior.

Requires MythicEnchants. Put the mechanic in an
[optional feature branch](Skills-Features) to omit it before parsing when its
provider is absent. This native integration works in both Free and Premium.

## Attributes

| Attribute | Description | Default |
| --- | --- | --- |
| `enchant` | Placeholder-aware namespaced enchantment ID. | empty, required |
| `level` | Placeholder-aware integer level; zero or less delegates to enchant removal. | `1` |
| `firetrigger` | Fire MythicEnchants' `ENCHANT_APPLY` trigger for the affected player. | `false` |
| `slot` | Equipment slot: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`. | `hand` |
| `var` | Optional bare skill-variable name for the result name and `<var>_success`. | empty |

## Apply a configured enchant

```yaml
ApplyConfiguredEnchant:
  Placeholders:
    example.enchant: minecraft:unbreaking
    example.level: 2
  Features:
    mythicenchants:
      Requires: plugin:MythicEnchants
      Skills:
      - applymenchenchant{enchant=<script.example.enchant>;level=<script.example.level>;slot=hand;var=applied} @self
      - message{m="<green>Enchant applied."} @self ?variableequals{var=skill.applied_success;value=true}
      - 'message{m="<red>Enchant failed: <skill.var.applied>."} @self ?!variableequals{var=skill.applied_success;value=true}'
```

Without an entity target, the caster's item is selected. With a target, such as
`@target`, the mechanic selects that entity's item. The provider must already
have the enchant ID in the server registry. This API application is not a
normal paid anvil operation: it does not charge XP or currency, and it does not
clamp the requested level to the enchant definition's maximum.

## Results

With `var=applied`, `<skill.var.applied>` receives the result name, such as
`SUCCESS`, `INVALID_TARGET`, `INVALID_CONFIG` or `CONDITION_FAILED`.
`<skill.var.applied_success>` is `true` only for `SUCCESS`. Results are reset
before each attempt, including invalid targets and empty slots, so an earlier
success cannot remain visible after a later failure.

Use a bare variable name such as `var=applied`; an optional `skill.` prefix is
normalized. The name starts with a letter or underscore and may contain letters,
digits, underscores, dots or hyphens, up to 101 characters after normalization.
Omitting `var=` preserves the previous behavior without creating result fields.

## Aliases

None.
