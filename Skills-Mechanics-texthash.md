## Description

Hashes text as UTF-8 and stores a lowercase hexadecimal digest in a skill variable.
The output keeps leading zeroes and has a fixed width: SHA-256 has 64 characters,
SHA-512 has 128, SHA-1 has 40, and MD5 has 32. Available in both editions.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `value` | Text to hash; resolves placeholders on each cast. | Empty text |
| `algorithm` | `sha256`, `sha512`, `sha1` or `md5`; hyphenated spellings also work. | `sha256` |
| `var` | Output skill variable. | Required |

Input is limited to 1 MiB of UTF-8. Invalid settings leave the output variable
unchanged. Literal values can run on either thread; placeholders require
synchronous execution.

## Example

```yaml
HashExample:
  Skills:
  - texthash{value=abc;algorithm=sha256;var=digest}
```

The digest is `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`.

## See Also

- [normalizetext](Skills-Mechanics-normalizetext): normalize text before comparison or hashing.
- [Web support](Addons-Web): URL and Base64 encoding in Premium.
