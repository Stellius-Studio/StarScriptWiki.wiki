## Description

Changes the current StarScript menu title for the evaluated player. The window remains open:
its holder, inventory contents, stations, and storage remain the same. A shared menu's other
viewers keep their own titles. The script's configured `Display:` still applies when reopened.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| title | t | New title, supporting placeholders and MiniMessage. | Empty title |

## Examples

```yaml
Skills:
- setstarmenutitle{title="<gold>Shop - Page <skill.var.page>"} @self
```

Ordinary chests, other plugins' windows, and native stations without a script `Menu:` are invalid
targets. A platform/window that cannot change its title returns an error; the mechanic does not
replace the inventory to work around that limitation.

## Aliases

None.
