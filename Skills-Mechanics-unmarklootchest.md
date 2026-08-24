## Description
Removes a [`marklootchest`](Skills-Mechanics-marklootchest) marker from the container at the
target location, turning it back into a plain container. Whatever items are currently inside are
left untouched — only the marker (table name, respawn interval, last-rolled timestamp) is erased.

No config.


## Examples
```yaml
Skills:
- unmarklootchest ~onSignal
```


## See Also
- [`marklootchest`](Skills-Mechanics-marklootchest) — the mechanic this one reverses.
