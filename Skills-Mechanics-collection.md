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

## First example: keep a list of prices

```yaml
Skills:
- collection{op=list;var=prices;value=[3,1,2]}
- collection{op=add;var=prices;value=5}
- collection{op=get;var=prices;key=0;into=first_price}
- collection{op=size;var=prices;into=count}
- 'message{m="First price: <skill.var.first_price>. Number of prices: <skill.var.count>."} @self'
```

The list becomes `[3,1,2,5]`. The message shows a first price of `3` and a count of `4`.
`op` chooses what to do, `var` names the list, and `into` names where to save an answer.
Editing operations update `var` unless you supply a different `into`.

## Named values: recipe details

```yaml
Skills:
- 'collection{op=map;var=recipe;value={"cost":3,"enabled":true}}'
- collection{op=set;var=recipe;key=cost;value=9}
- collection{op=get;var=recipe;key=cost;into=price}
- 'message{m="Recipe price: <skill.var.price>"} @self'
```

This changes the recipe's `cost` to `9`, reads it into `price`, and displays it.
Use `$recipe` when passing the whole group to another StarScript value field. Use
`<skill.var.price>` when including the selected value in a message.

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
| `sort` | Stable numeric ordering for numbers, otherwise case-insensitive text ordering. Nulls sort last ascending. Maps retain the sorted key order. |
| `filter` | Retain entries passing `condition` or a function returning boolean. |
| `transform` | Replace values using `expression` or a returning function; keep map keys. |
| `foreach` | Execute a metaskill per entry without changing the source. |
| `reduce` | Combine the entries into one answer, for example a total with `reduce=sum` or a sentence with `reduce=join`. Can also use a skill that returns an answer. |
| `encode`, `decode` | Convert to JSON text, or parse JSON from `value` (otherwise the source). |

Nonempty min/max reductions start with the first entry. Empty joins produce empty text.
An empty fallback incompatible with `type` fails conversion.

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
a lossless inventory backup. Limits: 10,000 value nodes, depth 32, and 1 MB JSON input.

## Advanced examples: sort, filter and total

```yaml
Skills:
- collection{op=list;var=numbers;value=[3,1,2];type=int}
- collection{op=copy;var=numbers;into=original}
- collection{op=sort;var=numbers}
- 'collection{op=transform;var=numbers;expression="<skill.var.entry>*2";type=int}'
- 'collection{op=filter;var=numbers;condition="variableInRange{var=skill.entry;value=>2}";into=filtered}'
- collection{op=reduce;var=filtered;reduce=sum;into=total}
- 'message{m="Original: <skill.var.original>. Result: <skill.var.filtered>. Total: <skill.var.total>."} @self'
```

The original stays `[3,1,2]`, the filtered result is `[4,6]`, and the total is `10`.

```yaml
Skills:
- 'collection{op=map;var=recipe;value={"cost":3,"details":{"enabled":true}}}'
- collection{op=set;var=recipe;key=cost;value=9;type=int}
- collection{op=get;var=recipe;key=details;path=enabled;into=enabled}
- collection{op=encode;var=recipe;into=recipe_json}
```

## See Also

- [Skills That Give Back a Result](Skills-Functions)
- [Typed commands](Skills-CustomCommands)
- [Complete example](Examples-CommandFunctions)
