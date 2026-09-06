## Description
Sets, advances or reads the displayed page of an existing book on a lectern. Pages
are **one-based**: page `1` is the first page. Updating the page also performs the
lectern's normal block update, including its redstone output.

The target must be a lectern in an already loaded chunk, with a book containing at
least one page. The book's text and item data are preserved.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| operation | action, mode | `set`, `add`, or `get` / `read`. Supports placeholders. | `set` |
| page | value | Page number for `set`, or signed page offset for `add`. Supports placeholders. | `1` |
| clamp | | Clamp the result to the book's page range. When false, an out-of-range result fails without changing the book. | `true` |
| var | variable | Skill variable receiving the current one-based page after any successful operation. `<var>_pages` receives the book's total page count. | `lecternpage` |

## Examples

```yaml
OpenChapter:
  Skills:
  - lecternpage{page=3} @Location{world=world;x=101;y=64;z=200}

NextPage:
  Skills:
  - lecternpage{operation=add;page=1} @Location{world=world;x=101;y=64;z=200}

PreviousPage:
  Skills:
  - lecternpage{operation=add;page=-1} @Location{world=world;x=101;y=64;z=200}

ReadLectern:
  Skills:
  - lecternpage{operation=get;var=page} @Location{world=world;x=101;y=64;z=200}
  - consolemessage{message="Page <skill.var.page> of <skill.var.page_pages>"}
```

## Aliases

- [x] setlecternpage

## See Also

- [`getblocknbt`](Skills-Mechanics-getblocknbt)
- [Paper lectern API](https://jd.papermc.io/paper/1.21.11/org/bukkit/block/Lectern.html)
