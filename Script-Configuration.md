# Configuration files for scripts

Available in the current development build for Free and Premium.

Both StarScript editions can bind a script file to a separate YAML configuration file.
Use this for operator choices such as prices, bounds, command names, menu layouts and
content catalogues. Binding happens before commands, menus and Mythic skill constructors
are parsed, so an integer remains an integer and a list remains a list.

This is an opt-in part of ordinary script loading. It does not require reflection or an
extension. Scripts without the header keep their existing behavior.

## Files and references

For a MythicMobs pack, keep the configuration outside `Scripts/`, where it will not be
mistaken for another script:

```text
MyPack/
  config.yml
  Scripts/
    island.yml
```

Example `config.yml`:

```yaml
command:
  name: island
  aliases: [is, sky]
economy:
  order-coins: 125
contracts:
  stone:
    material: COBBLESTONE
    amount: 32
    reward: 100
menus:
  island:
    Display: Island Home
    Size: 9
    Schema: ['U . . . . . . . .']
    Icons:
      upgrade:
        Mapping: U
        Material: STONE
        Display: Upgrade
        Lore: ['Example price: ${config.economy.order-coins} coins']
```

Example `Scripts/island.yml`:

```yaml
Configuration:
  File: ../config.yml
  Schema:
    command.name: {Type: string, Required: true, Pattern: '[a-z]+'}
    command.aliases: {Type: list, Required: true}
    economy.order-coins: {Type: integer, Required: true, Min: 0, Max: 1000000}
    menus.island: {Type: section, Required: true}

IslandGuide:
  Command:
    name: '${config.command.name}'
    aliases: '${config.command.aliases}'
  Menu: '${config.menus.island}'
  Skills:
  - openstarmenu{name=IslandGuide} @self
```

`File` is required. Relative paths start at the **script file's directory**, so a file
directly inside `Scripts/` uses `../config.yml`. A deeper script needs the corresponding
relative path. Absolute paths are also accepted. These are trusted script-author paths;
binding does not impose a pack-directory sandbox.

The top-level `Configuration` header is removed before normal script registration. The
header accepts only `File`, `Schema` and `Requires`. An ordinary legacy script named
`Configuration` remains a script when it does not declare those header fields.

| Reference | Result |
| --- | --- |
| `'${config.economy.order-coins}'` as an entire YAML value | The original integer, not its string representation. |
| `'${config.command.aliases}'` as an entire YAML value | A copied YAML list. |
| `'${config.menus.island}'` as an entire YAML value | A copied nested mapping, ready for the ordinary menu parser. |
| `'Price: ${config.economy.order-coins}'` | Text containing the scalar value. |
| `${config.contracts|json}` | Compact JSON; inside a skill/condition field, protected for Mythic tokenization. |
| `${config.messages.welcome|skill}` | A scalar transported safely inside a Mythic skill-line attribute. |

References inside copied configuration nodes are resolved too: the menu lore above uses
the same price as the economy setting. Missing/null references, unknown modifiers and
reference cycles reject the candidate file. Embedded mappings and lists require `|json`;
they are not converted to an ambiguous Java string. Dotted paths can also select a
zero-based list index, such as `${config.templates.0.name}`.

Plain embedded references are suitable for simple scalar fields. Use `|skill` for text
containing quotes, separators or line breaks in a skill attribute. This protects its
syntax; it does not disable that mechanic's normal text formatting or placeholder rules.

## Typed schema validation

`Schema` is optional. Without a rule, the referenced value must still exist and be a
supported bounded YAML value, but it has no domain-specific type/range constraint.
Define rules for every setting whose type or range matters to gameplay.

| Rule field | Meaning |
| --- | --- |
| `Type` | Required for a rule: `string`, `integer`, `number`, `boolean`, `list`, `section` or `any`. Aliases include `text`, `int`, `decimal`, `bool`, `map` and `object`. |
| `Required` | Require a non-null value. Default: `false`. |
| `Min`, `Max` | Inclusive numeric bounds. Numeric strings do not satisfy an integer/number rule. |
| `Enum` | Nonempty list of allowed values. |
| `Pattern` | A Java regular expression matching the complete string. |
| `RequireNonEmpty` | Reject an empty section/list or blank string. Default: `false`. |

Use `*` to validate each direct child of a section or list. It matches **one path
segment**, not an arbitrary recursive subtree. A rule may also contain child rules:

```yaml
Configuration:
  File: ../config.yml
  Schema:
    contracts:
      Type: section
      Required: true
      RequireNonEmpty: true
      '*':
        Type: section
        Required: true
        material: {Type: string, Required: true, Enum: [COBBLESTONE, WHEAT]}
        amount: {Type: integer, Required: true, Min: 1, Max: 4096}
        reward: {Type: integer, Required: true, Min: 0, Max: 1000000}
```

An operator can add another contract entry without bypassing those rules. Schema paths
can be written as nested mappings or dotted paths. Wildcard rules with `Required: true`
also reject an empty/missing match; use an explicit parent rule to make catalogue policy
clear.

These checks do not prove every gameplay relationship. For example, a valid material name
does not prove it is obtainable on an island, and valid individual prices do not prove
the absence of a profitable recipe loop. Keep those content checks in the pack's validation
and acceptance tests. Ordinary command/menu/trigger parsing still applies after binding.

## Required providers

`Requires` uses the same dependency expression operators as script features:

```yaml
Configuration:
  File: ../config.yml
  Requires: 'MythicMobs && MythicInstances && PlaceholderAPI && LuckPerms && (WorldEdit || FastAsyncWorldEdit)'
```

It supports `&&`, `||`, `!` and parentheses, with the existing plugin/addon/pack/built-in
feature names. Requirements are checked before binding or registering any script in the
file. A cached prior configuration cannot reactivate the file when its requirements are
unavailable. This is a loading requirement; ordinary permission, world-readiness and
gameplay authorization checks are still needed.

## Runtime collections

Binding is performed when the file loads, not for every cast. Pass a bound catalogue into
native collections when the script needs to select or iterate entries at runtime:

```yaml
ContractData:
  Skills:
  - collection{op=decode;value=${config.contracts|json};into=contracts}
  - collection{op=get;var=contracts;key=stone;path=reward;into=reward}
```

Place this script in a file with the `Configuration` header shown above. The `|json`
modifier preserves nested scalar/list/map data through Mythic's line parser, including
quotes and separator characters. It does not evaluate embedded Java or JavaScript.

Binding configuration is separate from showing current player/island values. The opening
skill can read those values, then use `<skill.var.NAME>` in menu title/display/lore text;
see [Values from the opening skill](Skills-Menus#values-from-the-opening-skill). Those
presentation values are copied per viewer at opening and refresh on reopen.

## Reload and failure behavior

A normal script reload rereads the configured file into a detached candidate. It checks
dependencies, YAML syntax, duplicate keys, bounded values, references and declared schema
before parsing the resolved script definitions. It does not write to `config.yml` or
publish an invalid candidate into the `readyaml`/`writeyaml` cache.

If configuration binding or structural script parsing fails, the candidate is rejected and
the error is reported. During the same server process, that script file's previous valid
resolved definitions are reparsed if their dependencies remain available. With no previous
snapshot, the file stays inactive. Restarting does not recover an invalid disk file from
an in-memory snapshot; fix the configuration before starting the server.

The boundary is **one script file**. Several files sharing the same `config.yml` are not
an atomic pack-wide reload. Keep a tightly coupled first implementation in one script
file, or supply a separate coordinated reload design. Downstream provider/runtime failures
are not made transactional by configuration binding. Existing actions and menus need the
pack's own version/stale-state rules when reloading during gameplay.

Configuration input is limited to 1 MiB, 10,000 values and nesting depth 32. Only plain
string-keyed mappings, lists, strings, booleans, finite numbers and null are accepted.
Quote dates if they should be text. YAML aliases are bounded, and cyclic/oversized resolved
data is rejected.

## See also

- [Scripts](Skills-Scripts)
- [Pack Scripts](Skills-PackScripts)
- [Lists and named values](Skills-Mechanics-collection)
- [readyaml](Skills-Mechanics-readyaml) for cast-time cached file reads
