# Optional script features

`Features:` adds optional parts of a script when their dependencies are available.
StarScript resolves these branches before parsing commands, triggers, conditions
and Mythic skills. An unavailable branch contributes no content, so its
provider-specific mechanics are never constructed.

This is a core feature in both Free and Premium. Use a newly built StarScript JAR
that includes this feature compiler; an older JAR labelled `1.1.3.5` may predate
it. Scripts without `Features:` keep their existing behavior.

## Add an optional reward

```yaml
OptionalPrisonReward:
  Skills:
  - message{m="<gold>Rank reward received."} @self
  Features:
    mythicenchants:
      Requires: plugin:MythicEnchants
      Skills:
      - createmenchbook{enchants=minecraft:unbreaking:1}
```

Calling `OptionalPrisonReward` always runs the base message. When MythicEnchants
is enabled at script load, the book mechanic is appended. Without it, the script
contains only the base message. Put optional `Commands:`, event bindings or other
script sections inside the same branch when those parts should also disappear.

An inline `?ispluginenabled{...}` checks a mechanic when it executes. `Features:`
decides whether that mechanic is parsed at all. You can use both: the branch
handles loading, and a runtime condition can handle later state changes.

## Declare features

Each feature belongs to one named script. Its key must start with a letter or
underscore, followed by letters, digits, underscores or hyphens, up to 64
characters. Feature names are case-insensitive and stored in lowercase.

```yaml
OptionalRewards:
  Features:
    base_rewards: true
    rpg: plugin:MythicRPG
    enchant_rewards:
      Enabled: true
      Description: Optional enchanted-book rewards
      Requires:
      - plugin:MythicEnchants
      - starscript:storage
      Skills:
      - createmenchbook{enchants=minecraft:unbreaking:1}
    combined_notice:
      Requires: feature:rpg && feature:enchant_rewards
      Skills:
      - message{m="<aqua>Both optional reward providers are available."} @self
```

The full mapping accepts these controls:

| Field | Default | Meaning |
| --- | --- | --- |
| `Enabled` | `true` | Select or disable this feature. Accepts a YAML boolean or the string `"true"`/`"false"`. |
| `Requires` | `"true"` | A dependency expression, or a nonempty list of expressions that must all pass. |
| `Description` | absent | Author-facing description; it is not merged into the script. |

All other fields form the script content to merge when the feature is enabled.
A boolean shorthand sets only `Enabled`; a string shorthand sets only
`Requires`. Quote literal dependency constants, such as `Requires: "true"`:
`Requires` expects strings, not YAML booleans.

`Enabled: false` wins even when dependencies are present. It is a static control,
so `Enabled: <script.some.runtime.switch>` is not supported. Put a runtime switch
in the branch's skills when players or administrators should change behavior
without changing the compiled branch.

## Dependency expressions

Expressions support `!`, `&&`, `||`, parentheses, and the constants `true` and
`false`. Precedence is `!`, then `&&`, then `||`.

```yaml
Requires: plugin:MythicEnchants && (plugin:MythicRPG || starscript:premium)
```

A list means AND across every entry:

```yaml
Requires:
- plugin:MythicEnchants
- feature:rewards
- "!plugin:ExampleDisabledProvider"
```

Dependencies use literal names at load time. They do not evaluate player
placeholders, permissions or skill variables.

| Token | What it checks |
| --- | --- |
| `plugin:MythicEnchants` | A Bukkit plugin with that name is enabled. Plugin-name matching is case-insensitive. |
| `addon:starscript:web` | A name or display name reported by StarScript as a managed addon or built-in Premium integration. A separate plugin is not automatically a StarScript addon. |
| `pack:StarPrison` | A named MythicMobs pack is present in MythicMobs' pack registry. |
| `starscript:storage` | A built-in StarScript capability. See the capability table below. |
| `feature:enchant_rewards` | Another feature declared in this same script. Forward references are allowed. |

Unqualified names first check a built-in capability name, then enabled plugins,
reported addons and registered packs. `MythicMobsPremium` and
`StarScriptPremium` are also recognized. Explicit namespaces avoid an accidental
match between a plugin, addon and pack with the same name.

`feature:` is local to the script declaration. It cannot refer to another
script's feature. Use a separate runtime `hasfeature{script=...}` condition to
inspect another script's resolved map.

### Built-in capabilities

| Query | Availability |
| --- | --- |
| `starscript:features`, `starscript:commands`, `starscript:menus`, `starscript:storage`, `starscript:collections`, `starscript:compound-triggers`, `starscript:custom-targeters` | StarScript is enabled. These capabilities are available in both editions. |
| `starscript:free` | StarScript is enabled and its Premium extension gate is off. |
| `starscript:premium`, `starscript:reflection` | StarScript is enabled and its Premium extension gate is on. |
| `starscript:workflows` | StarScript is enabled and `Workflows.Enabled` is true. |
| `starscript:web`, `starscript:geyser` | Premium support is enabled and the corresponding built-in integration is reported as available. |

Use a capability such as `starscript:storage` for content shared by both
editions. Requiring `starscript:free` specifically excludes an environment that
reports Premium support.

## How branches merge

StarScript starts with the script's normal content and merges enabled branches
in their YAML declaration order:

- Lists append, preserving base entries and then branch entries.
- Mappings merge recursively.
- Scalars and values with different types are replaced by the later value.
- `Enabled`, `Requires` and `Description` are branch controls and do not become
  script fields.

For example:

```yaml
MergeExample:
  Cooldown: 10
  Placeholders:
    example.label: Base
  Skills:
  - message{m="Base action"} @self
  Features:
    first:
      Cooldown: 5
      Placeholders:
        example.label: First
      Skills:
      - message{m="First optional action"} @self
    second:
      Requires: feature:first
      Cooldown: 2
      Placeholders:
        example.label: Second
      Skills:
      - message{m="Second optional action"} @self
```

Both features default to enabled. The effective cooldown is `2`, the label is
`Second`, and the three skill lines run in base, first, second order. A `Requires`
dependency controls availability; it does not change merge order. In particular,
putting `Conditions:` in a feature appends conditions to existing conditions.

Do not nest `Features:` inside a feature declaration. Declare sibling features
and connect them with `feature:name` dependencies instead.

## Reloads and invalid dependencies

Branch selection is fixed for the loaded script. Reload scripts after changing
`Enabled`, `Requires`, a provider or an addon. Runtime inspection does not
retroactively compile a branch that was omitted at load.

An unknown environment dependency is unavailable, so
`!plugin:ExampleDisabledProvider` can select fallback content. An unknown local
`feature:name`, a local cycle, a malformed expression or invalid control field
is a configuration error. The affected dependency chain stays disabled, even
when the invalid dependency appears under `!`. Errors are reported during
parsing; unaffected base content and valid branches can still load.

Expressions are limited to 16,384 characters, names to 256 characters, and
expression/local-dependency nesting to 128 levels.

## Read the resolved state

Every declared local feature gets a string placeholder:

```text
<script.feature.OptionalPrisonReward.mythicenchants>
```

The value is `true` or `false`. Keep the script name's exact spelling; the
feature key is lowercase. These generated values report the resolved branch,
including its dependencies and `Enabled` switch.

### `hasfeature`

`hasfeature` is a core condition in both editions. Alias: `scriptfeature`.

| Attribute | Aliases | Default | Meaning |
| --- | --- | --- | --- |
| `feature` | `name`, `requires` | empty | A boolean dependency expression. |
| `script` | | empty | Exact script name whose local feature map to inspect. Omit it to query the current installed environment. |

```yaml
FeatureStatus:
  Skills:
  - message{m="<green>MythicEnchants is enabled now."} @self ?hasfeature{feature=plugin:MythicEnchants}
  - message{m="<green>The reward branch was loaded."} @self ?hasfeature{script=OptionalPrisonReward;feature=mythicenchants}
```

Without `script=`, names refer to current plugins, addons, packs and built-in
capabilities. With `script=`, every name refers to that script's saved local
map; `feature:mythicenchants` and `mythicenchants` are equivalent. There is no
implicit current-script lookup. Unknown scripts, unknown or invalid local
features, and malformed expressions return false, including negated invalid
local references. A valid feature disabled by its requirements or switch can
still be tested with `!feature:name`.

### `featuremap`

`featuremap` reads a typed map of names to booleans. Alias: `getfeatures`.

| Attribute | Default | Meaning |
| --- | --- | --- |
| `script` | empty | Exact script name for its saved local map. Omit it for a current environment snapshot. |
| `var` | `features` | Bare skill-variable name to receive the map. |

```yaml
FeatureMaps:
  Skills:
  - featuremap{var=installed}
  - collection{op=get;var=installed;key=plugin:mythicenchants;into=mench_now}
  - featuremap{script=OptionalPrisonReward;var=reward_features}
  - collection{op=get;var=reward_features;key=mythicenchants;into=mench_loaded}
  - 'message{m="Enabled now: <skill.var.mench_now>. Reward branch loaded: <skill.var.mench_loaded>."} @self'
```

Environment-map keys use `plugin:lowercase_name`, `addon:lowercase_name`,
`pack:lowercase_key` and `starscript.capability`. The built-in map keys use a dot,
such as `starscript.storage`; the equivalent dependency query is
`starscript:storage`. Known disabled plugins have false entries; unrecognized
names need not have an entry. Local maps contain lowercase feature keys only.

A script without declarations returns an empty local map. An unknown script or
invalid destination name returns `INVALID_CONFIG`; there is no automatic
`<var>_success` field for this mechanic.

## MythicEnchants snapshots and results

These optional provider mechanics also work in both editions when
MythicEnchants is installed. Keep them inside a provider feature branch.

### `createmenchbook`

| Attribute | Default | Meaning |
| --- | --- | --- |
| `enchants` | empty, required | Placeholder-aware `id:level` entries separated by semicolons. Namespaced IDs use their final colon before the level. |
| `give` | `true` | Give the book to the caster. Set false to create only an item snapshot. |
| `var` | empty | Optional bare name for the item snapshot and `<var>_success`. Required with `give=false`. |

```yaml
PrisonEnchantPurchase:
  Features:
    mythicenchants:
      Requires: plugin:MythicEnchants
      Skills:
      - createmenchbook{enchants=minecraft:unbreaking:1;give=false;var=reward_book}
      - cancel ?!variableequals{var=skill.reward_book_success;value=true}
      - itemtransaction{give=var:reward_book;currency=prison.enchant.tokens;amount=2;var=purchase} @self
```

The snapshot path does not add items to inventory or drop them into the world.
It clears a previous destination value and sets `<var>_success` to `false`
before each attempt. Success stores an ItemStack clone and sets the flag to
`true`. It rejects malformed entries, nonpositive levels, or a result missing
any requested ID or exact level. IDs must already exist in the server enchantment
registry. New datapack enchant IDs can require a full server restart before
they are usable.

The helper does not clamp positive levels to a definition's maximum; configure
the intended limits yourself. The subsequent `itemtransaction` checks the real
snapshot, inventory room and token balance before giving the item and deducting
the cost together. If book creation fails, the guard prevents a purchase.

With the default `give=true`, the previous give/drop behavior is preserved:
players receive the book, inventory overflow drops at their location, and other
living casters drop it. This path retains permissive entry parsing. Optional
`var=` still records the created item, but its success flag does not guarantee
that every item fitted in inventory.

For multiple entries, quote the whole `enchants` value or encode its separators
as `<&sc>` so Mythic does not read them as separate mechanic attributes:

```yaml
Skills:
- createmenchbook{enchants=minecraft:unbreaking:1<&sc>minecraft:mending:1;var=book;give=false}
```

### `applymenchenchant`

`enchant=` and `level=` now resolve placeholders for each execution. The
existing `slot=` selector and `firetrigger=false` default are unchanged.

```yaml
ApplyConfiguredEnchant:
  Placeholders:
    reward.enchant: minecraft:unbreaking
    reward.level: 1
  Features:
    mythicenchants:
      Requires: plugin:MythicEnchants
      Skills:
      - applymenchenchant{enchant=<script.reward.enchant>;level=<script.reward.level>;slot=hand;var=applied} @self
      - message{m="<green>Enchant applied."} @self ?variableequals{var=skill.applied_success;value=true}
```

Optional `var=applied` receives the result name, such as `SUCCESS`,
`INVALID_TARGET`, `INVALID_CONFIG` or `CONDITION_FAILED`.
`<skill.var.applied_success>` is `true` only for `SUCCESS`; the result is reset
before each attempt, including an empty slot or invalid target. This mechanic
continues to delegate `level <= 0` to MythicEnchants' enchant-removal behavior.

Use bare variable names such as `var=book` and `var=applied`. These two Mench
helpers also normalize an optional `skill.` prefix. Read results through
`<skill.var.book_success>` or pass an item snapshot as `var:book`.

## Server pack usage

The Free and Premium versions of StarPrison, StarSkyblock, StarOneBlock and
StarKitPvP use these branches in their native integration YAML. Their
`addon-rpg.yml`, `addon-enchants.yml` and `addon-crucible.yml` files put optional
provider content under `Features:`. The enchant shops use `give=false` snapshots
and native item transactions. KitPvP uses result-aware enchant application for
unlocked perks on replacement kits.

The branch compiler is shared by both editions; each pack decides which
gameplay it adds. Provider availability does not create worlds, register a new
datapack enchant without a server restart, or replace each pack's normal setup.
