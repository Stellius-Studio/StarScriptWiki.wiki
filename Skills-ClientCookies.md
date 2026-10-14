## Client cookies

Client cookies carry small namespaced values across compatible Minecraft server transfers.
Use them for client preferences or transfer context. They are client-supplied data and must not
be treated as proof of permission or identity.

[storeclientcookie](Skills-Mechanics-storeclientcookie) writes a cookie;
[retrieveclientcookie](Skills-Mechanics-retrieveclientcookie) starts an asynchronous request.
The initiating skill chain continues immediately. Use a named `onsuccess`, `onerror`, or
`ontimeout` meta-skill for work that depends on retrieval.

Callbacks run with the requested player as caster and these string skill variables:

| Variable | Meaning |
|----------|---------|
| `cookie-id` | Caller-provided id, default `default`. |
| `cookie-request` | Unique request UUID. |
| `cookie-key` | Namespaced cookie key. |
| `cookie-state` | `PENDING`, `STORED`, `SUCCESS`, `ERROR`, `TIMEOUT`, or `UNSUPPORTED`. |
| `cookie-value` | Retrieved text/base64 value, or the stored input. |
| `cookie-error` | Error code, empty on success. |
| `cookie-found` | Whether retrieval supplied bytes; an absent cookie is successful with `false`. |
| `cookie-bytes` | Payload size in bytes. |

Callbacks accept one named meta-skill, not an inline skill list. They use their own cast context;
the original chain's other variables are not copied. A successful store means the server sent
the cookie; the client supplies no storage acknowledgement.

Query retained results with [clientcookieresult](Skills-Mechanics-clientcookieresult) or
[clientcookiestate](Skills-Conditions-clientcookiestate). Results are scoped to the requested
player and caller id. Reusing an id can replace its previous callback request when the new cookie
key is available; a retired request's response cannot update the replacement. Invalid key, encoding, timeout, or oversized store input
is rejected before replacing a valid request. Results remain available for ten minutes, with at
most 64 ids per player and 1024 ids globally. Exceeding a limit reports `REQUEST_LIMIT`; it does
not silently evict a result. Expired completed results are removed when results/requests are used.

The native cookie protocol has no request id: each player can have only one outstanding retrieval
for a given namespaced key. A different caller id cannot bypass this restriction. An attempt to
retrieve a busy key returns `ERROR` with `COOKIE_KEY_BUSY` in the initiating cast and error callback
variables, without replacing the previous result/request. Immediate admission failures such as
`REQUEST_LIMIT` also leave previous results intact and use the cast/callback variables.

Timeouts retire callback work and publish `TIMEOUT`, while the native retrieval future and key
reservation remain until the native response completes or the player disconnects. This prevents
a late response from satisfying a replacement request for that key. Script reload clears callback
work/results and suppresses old callbacks, while preserving unresolved transport reservations.
The same key can therefore remain busy after a timeout or reload. A send failure whose native
future was not returned also reserves the key until disconnect. There are at most 64 outstanding
transport keys per player and 1024 globally, including reservations retained across reloads.

Plugin shutdown suppresses callback work. Disconnect clears the session's callback state,
results, and key reservations; a new login cannot inherit the previous session's pending response.

Minecraft 1.20.5+ introduced cookies. Paper and modern Spigot expose the Bukkit cookie API;
missing or unsupported APIs report `UNSUPPORTED`. When PacketEvents is installed, known clients
older than 1.20.5 are rejected before sending. Without a known client version, API errors and the
retrieval deadline determine the outcome. Request timeouts are 1–120 seconds, default 10.

Payloads are limited to **5120 bytes**, including UTF-8 multibyte characters. `encoding=utf8`
stores text; `encoding=base64` decodes before storing and encodes retrieved bytes for output.
Use explicit keys such as `starscript:preferences`; bare or malformed keys are rejected.
