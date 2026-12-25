# Access

## Sign in as a person

For assistants that support remote MCP with OAuth and use an `http` or `https` redirect address.

1. The server answers `401` with a `WWW-Authenticate` header that points to its metadata, <https://zimun.online/.well-known/oauth-protected-resource/mcp/manage>.
2. The assistant registers itself (`POST /oauth/register`, public client, 10 registrations per hour and IP).
3. You sign in to Zimun in the browser and approve the listed permissions. PKCE is required; use `S256`.
4. The assistant receives an access token that lasts 15 minutes and renews it itself. It works on the management MCP only, not on the REST API.

What you can do depends on your role:

| Role | Permissions |
|---|---|
| Owner | all |
| Administrator | all, but an administrator cannot change the owner's or another administrator's record or role, and one limited to certain locations can change team members, services and resources only there (this limit does not apply to appointments or to reading) |
| Member | read only; a sign-in that asks for a write permission is refused. A member sees only their own appointments |

## Unattended, with a management API client

For scripts and agents with no person at the keyboard. The owner creates a client under **Settings → API Clients**, tab **Management API clients**; the secret is shown once.

```bash
curl -u "$ZIMUN_CLIENT_ID:$ZIMUN_CLIENT_SECRET" -d grant_type=client_credentials https://zimun.online/oauth/token
```

Send the returned token as `Authorization: Bearer <token>`. Such a client is not limited by a person's role: it can do whatever its permissions say, so give it only what it needs. It can be asked for at most 60 tokens a minute per IP. Deactivating, deleting or rotating a client stops new tokens; a token already issued keeps working for up to 15 minutes. Keep the secret on a server, never in a browser or a repository.

## Permissions

Each is `manage:<area>:read` or `manage:<area>:write`, for the areas `organization`, `team`, `services`, `resources`, `appointments`, `settings` and `api_clients`. Each tool lists the one it needs in [tools.md](tools.md). Only the owner, or a management API client within its own permissions, can create or change a management key; administrators can still manage booking keys. Still treat `api_clients:write` as full access, because it can create further keys.

## The switch

`Management MCP` in **Settings → MCP** applies to every tool call, from a person or an API client. With it off, a client can still connect and list the tools. In read-only mode, tools that need a `write` permission are refused. A suspended organization is read-only.

## Protocol

JSON-RPC over HTTPS `POST`. Protocol versions `2025-11-25`, `2025-06-18` and `2024-11-05`. The server offers tools only.
