## Description

Live per-player delivery/job receipt values. These use the player in the placeholder
context; they never combine every player's work into one value.

| Placeholder | Value |
|-------------|-------|
| `<script.work.count>` | Number of pending or ready entries. |
| `<script.work.ID>` | Current receipt status, or `MISSING`. |
| `<script.work.ID.status>` | Same as above. |
| `<script.work.ID.remaining>` | Nonnegative whole seconds until due. |
| `<script.work.ID.due>` | Due time in Unix seconds. |
| `<script.work.ID.kind>` | `DELIVERY` or `JOB`. |
| `<script.work.ID.reason>` | Last saved completion/failure reason. |
| `<script.work.ID.attempts>` | Number of execution attempts since queueing or explicit retry. |

Replace `ID` with the receipt's actual ID. Missing fields and non-player contexts return
empty text, except a missing receipt status returns `MISSING`. Avoid `count` as an ID
when using these placeholders. Ready does not imply that the player's inventory has room.

```yaml
Skills:
- |-
  message{m="Forge order: <script.work.forge-order.status>, due in <script.work.forge-order.remaining>s"} @self
```

See [Deliveries and Jobs](Skills-Mechanics-queuedelivery).
