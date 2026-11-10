# Editor API

The editor API lets an external panel work with StarScript YAML files. File access,
creation, saving, validation and explicit reloading are available on **Free and Premium**.
Profile endpoints require **Premium**. The bundled local panel also requires Premium.
See [Web Editor](Web-Editor) for listener setup and folder configuration.

## Authentication and transport

Every `/api/v1/` request requires an `Authorization: Bearer TOKEN` header. Tokens are never
accepted from a URL. JSON request bodies require `Content-Type: application/json`.
Configure separate tokens for different integrations:

```yaml
EditorAPI:
  Tokens:
  - Name: read-only-panel
    Token: 'replace-with-a-random-secret-of-at-least-32-characters'
    Scopes: [read]
  - Name: administrators
    Token: 'replace-with-another-random-secret-of-at-least-32-characters'
    Scopes: [read, write, reload, profile]
```

Each token needs at least 32 characters. Use randomly generated secrets, not the example
text above. Empty `Tokens` creates a 32-byte random token in `editor-access-token.txt` with
all four scopes. The Premium gate still applies to `profile`. Replace the configured secret
or generated file and restart to revoke a token. The API does not use browser cookies.

The server listens over HTTP. Use HTTPS at a reverse proxy for connections over an untrusted
network. `AllowedOrigins` contains exact cross-origin browser origins; CORS is not a substitute
for a token. Native server-to-server clients do not need an Origin header. An HTTPS proxy's
public origin must be explicitly allowed. Responses use `Cache-Control: no-store`.

## Endpoints

Paths below are relative to the API listener, for example `http://127.0.0.1:8766`.

| Method and path | Scope | Result |
|-----------------|-------|--------|
| `GET /api/v1/status` | `read` | API version, edition, capabilities, scopes, root ids and file-size limit. |
| `GET /api/v1/files` | `read` | `{files: [{root, path, bytes}], truncated}`. |
| `GET /api/v1/file?root=scripts&path=welcome.yml` | `read` | `{root, path, content, revision}` and an `ETag` header. |
| `POST /api/v1/file` | `write` | Create a YAML file; requires `If-None-Match: *`. Returns the document with status 201. |
| `PUT /api/v1/file` | `write` | Save an existing file; requires `If-Match` containing its revision. Returns the document. |
| `GET /api/v1/completions` | `read` | The suggestion and validation catalog for enabled plugins, with an `ETag`. Includes [catalogs supplied by installed plugins](Plugin-Catalogs). |
| `GET /api/v1/completions/external` | `read` | Only the plugin-supplied part, with its templates. |
| `POST /api/v1/validate` | `read` | Check draft YAML: `{valid, errors, notes}`. Does not save. |
| `POST /api/v1/validate-saved` | `read` | Queue server validation; returns a job with status 202. |
| `POST /api/v1/reload` | `reload` | Queue a StarScript reload; returns a job with status 202. |
| `GET /api/v1/job?id=ID` | `read` | Read a job's state and result. |
| `GET /api/v1/profile` | `profile`, Premium | Current report, or JSON `null` if no capture exists. |
| `POST /api/v1/profile/start` | `profile`, Premium | Start a capture and return its report. |
| `POST /api/v1/profile/stop` | `profile`, Premium | Stop and return the report. |
| `POST /api/v1/profile/clear` | `profile`, Premium | Clear it; returns `{cleared: true}`. |

File writes also require `AllowWrites: true`; reloading requires `AllowReload: true`.
Profiles require `Profiler.Enabled: true`. Access is checked at the endpoint, not just
hidden in the panel. Unknown paths and unsupported method/path combinations return 404.

The bundled panel's static files have no authentication because they contain no script
data or tokens. Every data request still requires authentication.

## Create, read and save

For create and save, send:

```json
{
  "root": "scripts",
  "path": "events/welcome.yml",
  "content": "Welcome:\n  Skills: []\n"
}
```

Use relative paths with forward slashes. Only YAML files under configured roots are allowed.
`..`, absolute paths, Windows alternate streams/device names and symbolic links are rejected.
Encode query parameters normally when reading paths containing spaces or other URL characters.

To update a document, fetch it first and retain its `revision`. This is the SHA-256 digest of
the original bytes. Send it as `If-Match: "REVISION"` with the PUT. A conflicting change returns
409; do not retry with a fresh revision until the user has reconciled the competing content.
Creation requires `If-None-Match: *` and never replaces an existing file.

Successful saves preserve the supplied text, make a bounded backup before replacing an
existing file, and suppress the StarScript development watcher's reaction to that saved content.
Save does not load or execute the new definitions. No delete or arbitrary-command endpoint
is provided. File changes and reloads are logged with the token's configured name.

## Validation and reload jobs

Draft validation takes `{"content":"YAML HERE"}`. Saved validation and reload take `{}`.
The draft check is YAML-only; saved validation invokes the existing StarScript validator.

Server validation and reload run through the server scheduler. Their HTTP request returns
202 instead of waiting for a server tick. Poll the returned job id:

```json
{
  "id": "a-job-id",
  "action": "reload",
  "state": "complete",
  "result": {"loaded": 12, "errors": []},
  "error": null
}
```

States are `queued`, `running`, `complete` and `failed`. A completed reload may still contain
definition errors in `result.errors`. Validation returns `result.errors` and `result.notes`.
Only one validation or reload job may run at a time; a competing request returns 409.
The last 32 jobs are retained in memory. Poll rather than repeating a mutating request after
202. A disconnected client does not cancel a job already accepted by the server.

Reload handles StarScript scripts and its custom targeters/compound triggers/compound
conditions. It does not run a full MythicMobs reload or reload extension bundles, and is not
a rollback transaction. A reload stops an active profile.

## Profile reports

Start with `{"script":null,"seconds":60}` for all scripts, or put a registered StarScript
skill name in `script`. `*` also selects all scripts. Stop and clear take `{}`.
The report uses `schemaVersion: 1`:

| Field | Contents |
|-------|----------|
| `running`, `filter`, `stoppedReason`, `elapsedNanos` | Capture state and elapsed window. |
| `droppedSamples` | Samples omitted because of limits or scopes finishing after stop. |
| `totals` | `calls`, `errors`, `activeNanos`, `mainThreadNanos`, `asyncNanos`. |
| `rows` | Per-script dispatch statistics plus active/main/async time. |
| `nodes` | Call-tree nodes with `id`, `parent`, `script`, `kind`, `source`, `label`, `thread`, timing and counts. |
| `timeline` | Buckets with `second`, `activeNanos`, `mainThreadNanos` and `calls`. |
| `stacks` | Sample counts by script, component, actual thread name, thread state and Java frames. |
| `sampleIntervalMillis` | Interval used to collect stack estimates. |
| `notes` | Measurement and coverage explanations. |

Node `parent: -1` means a root. Node kinds include `SCRIPT`, `CHECK`, `MECHANIC`, `CONDITION`
and `TARGETER`. Node and row timing fields use nanoseconds; `p95Nanos` is an approximate upper
histogram bound. `selfNanos` excludes measured child scopes. Row `totalNanos` describes
inclusive dispatches, while `activeNanos` sums time attributed to that script across its
observed components. Stack frames are ordered from the currently executing frame outward.
See [Script Profiler](Script-Profiler) before combining these fields in charts.

## Errors and bounds

Errors use `{"error":"explanation"}`. Common status codes are 400 for invalid input,
401 for missing/invalid authentication, 403 for scope/edition/config restrictions,
404 for unknown resources, 409 for revision/create/job conflicts, 413 for size limits,
415 for missing JSON content type, 422 for invalid YAML during save, and 428 for missing
revision/precondition headers. A filesystem that cannot support the required atomic operation
returns an error. The HTTP worker count and queue are bounded; clients should retry failed
reads with backoff and reconcile the outcome of writes before retrying them.

There are no cross-request sessions or server-side drafts. All configured roots are shared
by tokens, and job results are visible to tokens with `read` scope. This API is intended
for trusted server administrators, not tenant isolation between untrusted script authors.
