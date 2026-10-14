## Description

Sends a WebSocket ping control frame on an existing connection. Requires
Premium [Web support](Addons-Web). It uses the same connection ownership and
send queue as `websocketsend`; another owner's connection cannot be selected by
reusing its ID.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `id` | Existing WebSocket connection ID. | `default` |
| `scope` | Connection owner: `target`, `caster`, or `global`/`server`. Target falls back to the caster when absent. | `target` |
| `message` | Ping payload; resolves placeholders on each cast. | Empty |
| `encoding` | `text` for UTF-8, or `base64` for raw bytes. | `text` |

Payloads are limited to 125 bytes after decoding. Invalid encoding or oversized
payloads fail without enqueuing a frame. A disconnected/missing connection or a
full configured send queue returns `CONDITION_FAILED`. Success means the frame
was accepted into the send queue, not that a pong has arrived.

Received pong frames use the existing `~onWebSocket{event=pong}` trigger and
Base64 payload field. Received pings already receive an automatic pong; this
mechanic adds the ability to initiate a heartbeat.

## Example

```yaml
PingService:
  Skills:
  - websocketping{id=service;message=heartbeat;encoding=text}
```

Open `service` with `websocketopen` before running this skill.
