[Advanced Mechanics](Advanced-Mechanics) / Collections

## Description

`collection` keeps several values together in one skill variable. Use it for a list of
prices, a set of recipe details, or other values you want to read and update together.

There are two shapes:

- **List:** values in order, such as `[3,1,2]`. Each position has a number: the first is
  `0`, the second is `1`, and so on.
- **Map:** values with names, such as `{"cost":3,"enabled":true}`. A name such as `cost`
  is called a **key**. Here, "map" means named values, not a world map.

You can start with `list`, `add`, `get` and `size`. The more advanced operations below
are optional.

For complete callback skills and a worked shopping-list pipeline, continue to
[Collection callbacks and worked examples](Advanced-Collections). Collections do
not require the Premium Java reflection feature.

## First example: keep a list of prices

```yaml
ListPrices:
  Skills:
  - collection{op=list;var=prices;value=[3,1,2]}
  - collection{op=add;var=prices;value=5}
  - collection{op=get;var=prices;key=0;into=first_price}
  - collection{op=size;var=prices;into=count}
  - |-
    message{m="First price: <skill.var.first_price>. Number of prices: <skill.var.count>."} @self
```

The list becomes `[3,1,2,5]`. The message shows a first price of `3` and a count of `4`.
`op` chooses what to do, `var` names the list, and `into` names where to save an answer.
Editing operations update `var` unless you supply a different `into`.

## Source and destination: what changes

`var` selects the source. `into` selects the destination, so it determines whether
you replace that source or keep it for later. Collection edits work on copied
values, then save the result only after the operation succeeds.

```yaml
KeepOriginalPrices:
  Skills:
  - collection{op=list;var=prices;value=[3,1,2];type=int}
  - collection{op=sort;var=prices;into=sorted_prices}
  - collection{op=add;var=sorted_prices;value=8;type=int}
  - collection{op=encode;var=prices;into=original_json}
  - collection{op=encode;var=sorted_prices;into=sorted_json}
  - |-
    message{m="Original: <skill.var.original_json>. Sorted copy: <skill.var.sorted_json>."} @self
```

The original is `[3,1,2]`. The second list is `[1,2,3,8]`. Leaving `into` out of
the sort would replace `prices` instead. Leaving `into` out of `size` saves to
`prices_result`, because queries use a different default from edits.

`copy` also defaults to the source variable. Supply a different `into` to keep a
separate copy: `collection{op=copy;var=prices;into=backup}`.

## Named values: recipe details

```yaml
Skills:
- collection{op=map;var=recipe;value={"cost":3,"enabled":true}}
- collection{op=set;var=recipe;key=cost;value=9}
- collection{op=get;var=recipe;key=cost;into=price}
- |-
  message{m="Recipe price: <skill.var.price>"} @self
```

This changes the recipe's `cost` to `9`, reads it into `price`, and displays it.
Use `$recipe` when passing the whole group to another StarScript value field. Use
`<skill.var.price>` when including the selected value in a message.

## Keys, indices and nested values

Map keys are exact names and are case-sensitive. List indices start at `0` and
must be within the list. `set` replaces an existing list position; `add` appends
one value and does not insert at an index. Removing an entry shifts later indices.

```yaml
EditListPositions:
  Skills:
  - collection{op=list;var=names;value=["apple","bread","carrot"]}
  - collection{op=set;var=names;key=1;value=melon;type=text}
  - collection{op=remove;var=names;key=0}
  - collection{op=get;var=names;key=0;into=first}
  - |-
    message{m="New first entry: <skill.var.first>"} @self
```

After replacement the list is `["apple","melon","carrot"]`. After removal it
is `["melon","carrot"]`, so the new index `0` contains `melon`.
`remove;value=melon` without a list key removes all equal entries. Equality uses
the stored values, so the number `3` and the text `"3"` are different.

Use `key` to select one entry, then `path` to read inside it:

```yaml
ReadNestedRecipe:
  Skills:
  - collection{op=map;var=recipe;value={"details":{"enabled":true,"ingredients":["apple","bread"]}}}
  - collection{op=get;var=recipe;key=details;path=ingredients.1;into=ingredient}
  - |-
    message{m="Second ingredient: <skill.var.ingredient>"} @self
```

The result is `bread`. A path can walk through map keys and list indices using
dots. It is a read/selection path, not a nested-write instruction. To change a
nested map, `get` it into another variable, edit that variable, and `set` it back
with `value=$variable`. `path` is not used by `set`, `add` or `remove`.

An absent map key or unresolved nested path gives null and clears the destination
variable while reporting success. A direct out-of-range list `key` fails instead.
Use `contains;key=...` to check whether a key exists; this distinguishes an absent
key from a present map key whose value is null.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| op | operation | Operation below. | `list` |
| var | variable | Source variable, or variable to create. | `collection` |
| into | result | Destination. | Source for edits; `<var>_result` for `get`, `size`, `keys`, `values`, `contains`, `reduce`, `encode` |
| value | values | Literal, JSON, `$variable` or placeholder input. | None |
| type | | Element, inserted value, transformed value or reduction result type. | `any` |
| key | | Exact map key or list index; accepts placeholders. | None |
| path | | Dot-separated nested path for `get`, `sort` or built-in reduction. | Whole selected value |
| descending | | Reverse sort order. | `false` |
| condition | | Mythic caster condition for each filtered entry. | None |
| skill | | Callback metaskill for `filter`, `transform`, `foreach` or `reduce`. | None |
| expression | | Numeric Mythic expression for `transform`. | None |
| reduce | | Built-in `sum`, `product`, `min`, `max` or `join`. | `sum` |
| initial | | Initial accumulator; empty fallback for min/max. | `0`; `1` for product; empty text for join; null for min/max |
| separator | | Text between joined entries. | `,` |

`var` and `into` are skill variable names. `value=$other` and an exact
`value=<skill.var.other>` retain the datatype. JSON string values can contain placeholders
or native variable references. Bare numbers and booleans become native values; use `type=text`
when text is required.

### What `type` applies to

`type` is a conversion rule for this operation, not a permanent schema attached
to the variable. With `op=list`, `type=int` converts every entry to a whole number.
With `op=map`, it converts every map value while keys remain text. A later `add`
needs its own `type=int` if you want to keep enforcing that rule.

For `set` and `add`, the rule applies to the value being inserted. For `transform`
it applies to each returned value, and for `reduce` to the final answer. Reads,
sorting, filtering and `decode` do not enforce `type`. To validate decoded data,
follow `decode` with `op=list` or `op=map` and the appropriate `type`.

Common types are `any`, `text`, `int`, `decimal`, `boolean`, `list` and `map`.
Nested types such as `map<int>` work when each entry is itself a map of whole
numbers. An `int` conversion requires an exact 32-bit integer: `2.5` fails rather
than silently rounding. A heterogeneous record such as a name plus a price usually
needs `any`, or `type=map` when making a list of such records.

## Operation reference

| Operation | Behavior |
|-----------|----------|
| `list`, `map` | Create from `value`, or create an empty collection. Validate each element/map value with `type`. |
| `set` | Replace the list entry at `key`, or set a map key. |
| `add` | Append one list value, or set/replace a map key. Does not merge whole collections. |
| `remove` | Remove `key`. Without a list key, remove all entries equal to `value`. Map edits require a key. |
| `get` | Read a key and optional nested path. Missing map keys/paths give null; invalid list indices fail. |
| `size` | Count entries. |
| `keys`, `values` | Produce a list of keys or values. List keys are index strings. |
| `contains` | Test key existence if `key` is supplied, otherwise exact value equality. |
| `clear`, `copy` | Empty the collection, or copy it to `into`. |
| `merge` | Merge `value` into a map/list; `deep=true` recurses into matching container types. |
| `sort` | Stable numeric ordering for numbers, otherwise case-insensitive text ordering. Nulls sort last ascending. Maps retain the sorted key order. |
| `filter` | Retain entries passing `condition` or a function returning boolean. |
| `transform` | Replace values using `expression` or a returning function; keep map keys. |
| `foreach` | Execute a metaskill per entry without changing the source. |
| `reduce` | Combine the entries into one answer, for example a total with `reduce=sum` or a sentence with `reduce=join`. Can also use a skill that returns an answer. |
| `encode`, `decode` | Convert to JSON text, or parse JSON from `value` (otherwise the source). |

Nonempty min/max reductions start with the first entry. Empty joins return `initial`,
which defaults to empty text.
An empty fallback incompatible with `type` fails conversion.

## Merge maps and lists

`collection{op=merge;var=base;value=$patch;deep=true;arrays=append;into=result}`
requires two maps or two lists. Patch values override matching scalars, including
explicit nulls; null does not delete a map key. New map keys follow existing
keys in patch order. With `deep=false` (default), a matching nested map/list is
replaced wholesale. With `deep=true`, matching nested maps are merged recursively.

`arrays=replace` is the default. `arrays=append` concatenates source entries
before patch entries. This setting applies to root lists and matching nested
lists reached by deep merge. A shallow map merge still replaces a list-valued
key. Duplicate list values are retained.

Both inputs are copied. A different `into` preserves `base`; leaving it out
replaces `base`. The patch stays unchanged. Invalid root types or exceeded
collection limits fail before changing either output or source.

```yaml
MergeSettings:
  Skills:
  - collection{op=map;var=base;value={"shop":{"enabled":true,"cost":5}}}
  - collection{op=map;var=patch;value={"shop":{"cost":9}}}
  - collection{op=merge;var=base;value=$patch;deep=true;into=merged}
```

`merged` is `{"shop":{"enabled":true,"cost":9}}`; the inputs stay unchanged.

## Advanced: run a skill for each entry

A callback is a skill that runs for each entry. Each run gets its own skill variables:
`entry` is the current value, `entry-key` is its key, and `entry-index` is its position
in this pass. For `reduce`, `accumulator` is the running answer so far. Typed callbacks can declare `Parameters:` named `value`, `key`, `index`
and `accumulator`; only declared parameters are supplied. Indices count iteration order.

`filter`, `transform` and callback `reduce` require StarScript functions with `Returns:`.
`foreach` also accepts ordinary Mythic skills; their conditions/cooldowns can skip entries.

## Results, failures and storage

`collection_success` is `true` or `false`; `collection_error` explains a failure. Source and
destination values are changed only after success. Failed operations preserve their previous
values, so check success before using a result. Callback world/player effects are not undone.

Lists and maps belong to the current skill execution; they are not automatically saved
for a later cast or server restart. Values are copied when read, written or passed to a
skill through `skillresult`. Encode/decode can carry JSON-compatible data through existing
text storage, but entities become UUID strings and items become provider IDs. JSON is not
a lossless inventory backup. Limits: 10,000 value nodes, depth 32, and 1,000,000
characters of JSON input.

## Advanced examples: sort, filter and total

```yaml
Skills:
- collection{op=list;var=numbers;value=[3,1,2];type=int}
- collection{op=copy;var=numbers;into=original}
- collection{op=sort;var=numbers}
- collection{op=transform;var=numbers;expression="<skill.var.entry>*2";type=int}
- collection{op=filter;var=numbers;condition="variableInRange{var=skill.entry;value=>2}";into=filtered}
- collection{op=reduce;var=filtered;reduce=sum;into=total}
- |-
  message{m="Original: <skill.var.original>. Result: <skill.var.filtered>. Total: <skill.var.total>."} @self
```

The original stays `[3,1,2]`, the filtered result is `[4,6]`, and the total is `10`.

```yaml
Skills:
- collection{op=map;var=recipe;value={"cost":3,"details":{"enabled":true}}}
- collection{op=set;var=recipe;key=cost;value=9;type=int}
- collection{op=get;var=recipe;key=details;path=enabled;into=enabled}
- collection{op=encode;var=recipe;into=recipe_json}
```

## See Also

- [Collection callbacks and worked examples](Advanced-Collections)
- [Advanced Mechanics](Advanced-Mechanics)
- [Skills That Give Back a Result](Skills-Functions)
- [Typed commands](Skills-CustomCommands)
- [Complete example](Examples-CommandFunctions)

## Online player UUIDs

`collection{op=onlineplayers;var=online}` snapshots the online players' UUIDs into an ordered list at cast time. Use `into=` to choose a different result variable. Each UUID can be used as `skullowner` on a player-head descriptor or passed to a typed skill.
