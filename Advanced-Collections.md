# Collection callbacks and worked examples

[Advanced Mechanics](Advanced-Mechanics) / [Collections reference](Skills-Mechanics-collection)

This page builds on lists, maps, `var` and `into`. It shows how to process records,
call a skill for every entry, and turn the results into a total or JSON text.
Save each complete example, including its callback definitions, in a StarScript
script file or a pack's `Scripts/` folder.

## What each processing operation does

| Operation | Result | Does a callback need `Returns:`? |
|-----------|--------|----------------------------------|
| `filter` | Keeps entries whose condition or callback passes. | Yes, when using `skill=`; return a boolean. |
| `transform` | Replaces each entry's value with a calculated answer. | Yes, when using `skill=`. An `expression=` can be used instead. |
| `foreach` | Runs a skill per entry; preserves the source values. | No. Ordinary Mythic skills also work. |
| `reduce` | Combines entries into one answer. | Yes, when using `skill=`. Built-in reducers do not need a callback. |

Lists remain lists after filtering or transformation. Maps retain their keys and
remain maps. Sorting is stable, so values with equal sort keys keep their previous
relative order. With `path=cost`, sorting compares the `cost` inside each record.
Numbers compare numerically; other values compare as case-insensitive text. Null
sort keys are last ascending and first with `descending=true`.

## The values a callback receives

A callback is a skill StarScript calls for each entry. Each call gets its own
skill-variable context. These names are available inside it:

| Skill variable | Meaning |
|----------------|---------|
| `entry` | Current entry's value, including a whole record/map. |
| `entry-key` | Map key, or list index represented as text. |
| `entry-index` | Zero-based position in this iteration pass. |
| `accumulator` | Running answer for a reduction. |

A typed callback can declare `Parameters:` named `value`, `key`, `index` and
`accumulator`. Only the names it declares are supplied as typed inputs. Read them
through `param-value`, `param-key`, `param-index` and `param-accumulator`. List keys
and indices describe the current source of this pass, not a permanent original ID.

Returning callbacks use [skill results](Skills-Functions): `Returns:` declares
the answer type and `sendresult` sends the answer back. They must finish
synchronously, without delays, repeats with intervals or asynchronous work.
An invalid input, skipped returning skill or missing/wrong answer fails the
collection operation. An ordinary `foreach` skill can be skipped by its conditions
or cooldown without producing a returning-function error.

## Worked example: filter a basket, sort it and calculate a total

This basket contains two enabled purchases and one disabled record. All three
skill definitions below belong in the same StarScript file.

```yaml
BasketTotalDemo:
  Skills:
  - collection{op=list;var=basket;type=map;value=[{"name":"bread","quantity":2,"unit":5,"enabled":true},{"name":"apple","quantity":3,"unit":4,"enabled":true},{"name":"stone","quantity":64,"unit":1,"enabled":false}]}
  - collection{op=filter;var=basket;skill=BasketEntryEnabled;into=enabled_basket}
  - collection{op=sort;var=enabled_basket;path=unit}
  - collection{op=transform;var=enabled_basket;skill=BasketEntryCost;type=int;into=line_costs}
  - collection{op=reduce;var=line_costs;reduce=sum;type=int;into=total}
  - collection{op=encode;var=line_costs;into=costs_json}
  - |-
    message{m="Line costs: <skill.var.costs_json>. Total: <skill.var.total>."} @self

BasketEntryEnabled:
  Parameters:
    value: {type: map}
  Returns: boolean
  Skills:
  - collection{op=get;var=param-value;key=enabled;into=enabled}
  - sendresult{value=$enabled}

BasketEntryCost:
  Parameters:
    value: {type: map}
  Returns: int
  Skills:
  - collection{op=get;var=param-value;key=quantity;into=quantity}
  - collection{op=get;var=param-value;key=unit;into=unit}
  - sendresult{expression="<skill.var.quantity>*<skill.var.unit>"}
```

| Step | Saved result |
|------|--------------|
| Create `basket` | Bread, apple and stone records in that order. |
| Filter into `enabled_basket` | Bread and apple; `basket` still has all three records. |
| Sort by `unit` | Apple at 4 per item, then bread at 5 per item. |
| Transform into `line_costs` | `[12,10]`, from `3*4` and `2*5`. The sorted records remain available. |
| Sum into `total` | `22`. |

The message displays `Line costs: [12,10]. Total: 22.` This example only calculates
data; it does not remove currency or deliver items.

The callback reads a record from its typed `param-value` variable. Its temporary
variables do not overwrite the caller's variables. `into=line_costs` keeps the
records available instead of replacing them with numbers.

## Worked example: transform named values

```yaml
DoubleNamedPrices:
  Skills:
  - collection{op=map;var=prices;value={"apple":4,"bread":5};type=int}
  - collection{op=transform;var=prices;skill=DoublePrice;type=int;into=doubled}
  - collection{op=keys;var=doubled;into=names}
  - collection{op=values;var=doubled;into=amounts}
  - collection{op=encode;var=doubled;into=prices_json}
  - |-
    message{m="Doubled prices: <skill.var.prices_json>"} @self

DoublePrice:
  Parameters:
    value: {type: int}
  Returns: int
  Skills:
  - sendresult{expression="<skill.var.param-value>*2"}
```

`doubled` is `{"apple":8,"bread":10}`. The callback changes each value while
retaining its key. `names` is `["apple","bread"]` and `amounts` is `[8,10]`.
To make the same calculation without a separate callback, use
`expression="<skill.var.entry>*2"` on `transform` and omit `skill`.
If both are supplied, `skill` takes precedence. For `filter`, `skill` likewise
takes precedence over `condition`.

## Worked example: display each named entry

```yaml
ShowPriceList:
  Skills:
  - collection{op=map;var=prices;value={"apple":4,"bread":5};type=int}
  - collection{op=foreach;var=prices;skill=ShowOnePrice}

ShowOnePrice:
  Skills:
  - message{m="<skill.var.entry-key> costs <skill.var.entry> (position <skill.var.entry-index>)."} @self
```

This sends `apple costs 4 (position 0).` and `bread costs 5 (position 1).`
The callback has no return contract because it performs an action. `foreach`
does not change the caster or automatically select an entry as an entity target.
`@self` still targets the caster. Changing a callback's local variables does not
edit the original collection; use `transform` for a replacement value.

## Built-in reductions and empty inputs

| Reducer | Behavior on nonempty input | Empty input |
|---------|----------------------------|-------------|
| `sum` | Add entries to `initial`, which defaults to 0. | `initial`, normally 0. |
| `product` | Multiply entries starting at `initial`, normally 1. | `initial`, normally 1. |
| `min`, `max` | Start with the first selected value, then compare the rest. | `initial`, normally null. |
| `join` | Join text with `separator`; the first entry replaces `initial`. | `initial`, empty text by default. |

For records, `path=cost` selects the value used by a built-in reducer. For callback
reductions, the callback receives the full entry and selects its own fields.
`type` converts the final answer. For example, an empty `min` with `type=int`
needs a compatible `initial=0`, since null cannot become an integer. `initial`
does not clamp a nonempty `min` or `max`; their first entry is the starting value.

```yaml
JoinNames:
  Skills:
  - collection{op=list;var=names;value=["apple","bread","carrot"]}
  - collection{op=reduce;var=names;reduce=join;separator=" / ";into=label}
  - |-
    message{m="Available: <skill.var.label>"} @self
```

This produces `Available: apple / bread / carrot`.

## Worked example: a custom accumulator

```yaml
TotalWithStartingFee:
  Skills:
  - collection{op=list;var=costs;value=[12,10];type=int}
  - collection{op=reduce;var=costs;skill=AddToRunningTotal;initial=5;type=int;into=total}
  - |-
    message{m="Total including the starting fee: <skill.var.total>"} @self

AddToRunningTotal:
  Parameters:
    value: {type: int}
    accumulator: {type: int}
  Returns: int
  Skills:
  - sendresult{expression="<skill.var.param-accumulator>+<skill.var.param-value>"}
```

The accumulator starts at `5`. The first call returns `17` after adding `12`.
The next call receives `17` and returns `27` after adding `10`. The last returned
value becomes `total`. On an empty input, the callback never runs and the result
is the initial value converted through `type`.

## Worked example: JSON and nested edits

```yaml
RecipeJsonRoundTrip:
  Skills:
  - collection{op=map;var=recipe;value={"name":"apple","details":{"cost":4,"enabled":true}}}
  - collection{op=get;var=recipe;key=details;into=details}
  - collection{op=set;var=details;key=cost;value=9;type=int}
  - collection{op=set;var=recipe;key=details;value=$details}
  - collection{op=encode;var=recipe;into=recipe_json}
  - collection{op=decode;var=restored;value=$recipe_json}
  - collection{op=map;var=restored;value=$restored}
  - collection{op=get;var=restored;key=details;path=cost;into=cost}
  - |-
    message{m="Restored cost: <skill.var.cost>"} @self
```

The displayed cost is `9`. Reading `details` creates a copied value. Editing it
does not change `recipe` until the third editing step writes it back using
`value=$details`. Encoding produces JSON text; decoding parses it back to native
values. The following `op=map` verifies that the decoded value has map shape.

`encode` and `decode` do not save anything to disk or a database. Pass the encoded
text through an appropriate [storage mechanic](Skills-Mechanics) if it must survive
another execution or restart. JSON preserves ordinary lists, maps, strings,
numbers, booleans and nulls. Entity references become UUID strings and items become
provider IDs; decoding does not reconstruct a live entity or a full item backup.
JSON numbers also do not provide the reflection layer's exact 64-bit-long guarantee.

## Worked example: report failure before using an old result

```yaml
CollectionFailureDemo:
  Skills:
  - collection{op=list;var=prices;value=[3,1,2];type=int}
  - collection{op=get;var=prices;key=0;into=selected}
  - collection{op=get;var=prices;key=99;into=selected}
  - |-
    message{m="Read failed: <skill.var.collection_error>"} @self ?CompareValues{val1=<skill.var.collection_success>;val2=false;op=EQUALS}
  - |-
    message{m="Selected: <skill.var.selected>"} @self ?CompareValues{val1=<skill.var.collection_success>;val2=true;op=EQUALS}
```

The second `get` fails because index `99` does not exist. `selected` still contains
the old value `3`, but the success-gated message does not use it. The failure
message reports the invalid index. Check `collection_success` immediately after
the operation: the next collection operation overwrites both status variables.

Failed operations preserve the previous source and destination. Successful null
results clear their destination instead. Callback side effects, such as messages
already sent, are not rolled back if a later entry fails. Avoid treating a collection
pipeline as an all-or-nothing inventory or currency transaction.

Collections allow up to 10,000 value nodes, nesting depth 32 and JSON input up to
1,000,000 characters. Nested records count toward the node limit. Processing and
callbacks run synchronously, so a large list with expensive callbacks can occupy
a server tick even when it fits within these limits.
