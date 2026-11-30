## Description

Read and update typed flags by key. Persistent flags use StarScript storage. `scope=skill` uses the current cast's skill variables and supports temporary nested values.

## Address

| Attribute | Description | Default |
| --- | --- | --- |
| scope | `skill`, `global`, `player`, `entity`, `world`, `custom`, `npc`, or `conversation`. | `player` |
| key / k | Literal storage key or placeholder. | Required unless using `keyparts` |
| keyparts | List of scalar pieces to concatenate into one key. The computed part uses 1–64 letters, digits, underscores or hyphens. | Empty |
| keyprefix / foldkey | Optional literal prefix and lowercasing for the computed part of `keyparts`. | Empty / `false` |
| group | Address for `scope=custom`. | Empty |
| npc | Explicit stable NPC key; otherwise reads `npc-key` from the current interaction. | Event context |
| owner | Player UUID for `player` or `conversation`, including an offline owner. | Targeted player or caster |
| path / pathsegments | Dotted map path or list of explicit map keys. Use one spelling. Supports up to 16 segments. Explicit segments may concatenate a nested list of scalar pieces. | Flag root |
| pathseparator / foldpath | Reject this separator inside explicit path segments, or lowercase explicit segments. | Empty / `false` |

Entity and world scopes use the selected entity or current location. A conversation key combines the player UUID and the stable NPC key.

## Operations

| Attribute | Description | Default |
| --- | --- | --- |
| op / operation | `get`, `has`, `set`, `remove`, `append`, `removevalue`, `removeall`, `listappend`, `listset`, `listremove`, `add`, `subtract`, `multiply`, `divide`. | `get` |
| value / values | A single input value or a list of inputs for an operation that accepts a batch. | Empty |
| index | One-based index or `last` for `get`, `listset`, `listremove`, or arithmetic on a list entry. | Whole value |
| default | Fallback value for a missing `get`. | Empty |
| ttl / expires | Expiry duration for persistent flags, such as `30s` or `2m`. Use `0` for no expiry. `scope=skill` supports only `0`. | `0` |
| fresh | Request a fresh storage read for `get` and `has`. | `false` |
| ignorecase | Compare text without case distinctions when removing values. | `false` |
| coercelist | Treat an existing scalar as a one-entry ordered list for list operations. | `false` |
| numberformat | `number` for ordinary arithmetic or `decimaltext` for precise decimal text. | `number` |
| resetancestors | Replace incompatible scalar ancestors when writing a nested key. | `false` |
| reservepath / reservepathsegments | Map whose keys the indexed `append` operation skips when picking the next numeric key. | Empty |
| var / into | Result variable prefix. | `flag` |

`append` and `removevalue` / `removeall` operate on maps with numeric keys; removal keeps the other keys in place. `listappend`, `listset`, and `listremove` operate on ordered lists. `listset` accepts `values=` for a replacement list or `index=` and `value=` for a single entry.

The result is `<skill.var.flag>`, with `flag_present`, `flag_remaining` in seconds, and `flag_status`. For `has` the result is a boolean. A `get` fallback still reports `flag_present=false`.

## Example

```yaml
Skills:
- scriptflag{op=add;scope=player;key=workshop;path=deliveries;value=1;var=received} @self
- message{m="Deliveries made <skill.var.received>"} @self
```

See [hasscriptflag](Skills-Conditions-hasscriptflag) to test a flag in a condition.
