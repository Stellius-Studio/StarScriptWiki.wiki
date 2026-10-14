## Description

Normalizes Unicode text so equivalent character sequences have a consistent form.
For example, NFC turns a separate `e` and combining acute accent into `é`.
Available in both editions.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `value` | Text to normalize; resolves placeholders on each cast. | Empty text |
| `form` | `NFC`, `NFD`, `NFKC` or `NFKD`. | `NFC` |
| `stripmarks` | Remove Unicode combining marks, then apply the selected form. | `false` |
| `var` | Output skill variable. | Required |

NFC/NFD preserve canonical distinctions; NFKC/NFKD also fold compatibility
characters such as full-width letters. `stripmarks=true` removes all combining
marks, including marks used by languages beyond Latin. It does not change case.
Input and output are each limited to 1 MiB of UTF-8.

Invalid settings leave the output variable unchanged. Literal values can run on
either thread; placeholders require synchronous execution.

## Example

```yaml
NormalizeSearchText:
  Skills:
  - normalizetext{value=Crème;form=NFC;stripmarks=true;var=search_text}
```

`search_text` is `Creme`.

## See Also

- [texthash](Skills-Mechanics-texthash)
