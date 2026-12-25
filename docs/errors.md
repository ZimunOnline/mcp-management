# Errors

Errors are JSON-RPC error objects. For the access problems below the HTTP status matches the code:

| HTTP | Meaning | What to do |
|---|---|---|
| 401 | no token, or an expired or invalid one | sign in again or fetch a new token |
| 403 | `Management MCP is not available for this organization` | the plan has no management MCP |
| 403 | `Management MCP is not enabled for this organization` | the owner turns it on in Settings → MCP |
| 403 | `Management MCP is in read-only mode for this organization` | the owner changes the access mode; a suspended organization stays read-only |
| 403 | `Invalid manage scope` or `Insufficient scope` | the sign-in or client lacks the permission |

A request from a browser origin that is not allowed gets HTTP 403 with code -32600.

Errors from a tool itself arrive with HTTP 200 and one of these codes:

| Code | Meaning |
|---|---|
| -32601 | unknown tool |
| -32602 | `params` or `arguments` has the wrong shape |
| 400 | a value was refused, or an argument is missing or unknown; the message says which |
| 403 | not allowed, for example attendance tracking is off, or a key with more permissions than yours |
| 404 | no such record, or not visible to you |
| 409 | the time conflicts or the booking cannot be moved |
| 422 | a legal confirmation is missing in Settings; the message says which |
| -32000 | internal error |
