# Zimun management MCP

Run your [Zimun](https://zimun.online) business from an AI assistant: services, team, resources, appointments and settings.

```
https://zimun.online/mcp/manage
```

This is for the business itself. For customers booking an appointment, see [mcp-booking](https://github.com/ZimunOnline/mcp-booking).

## Before you connect

1. The organization is on **Pro or Advanced**.
2. The owner switched **Management MCP** on under **Settings → MCP**, in *Full access* or *Read-only*. The data processing agreement must be on record first.

## Connect

Add the URL above as a remote (HTTP) MCP server in your assistant and sign in with your Zimun account when it asks. In Claude Code:

```bash
claude mcp add --transport http zimun-manage https://zimun.online/mcp/manage
```

Then run `/mcp` and choose to authenticate. Details and unattended use: [docs/access.md](docs/access.md).

## Before you let an assistant change things

- Start with **Read-only** if you only want answers.
- Deleting a team member, service, resource or API key is permanent.
- Cancelling or rescheduling emails the customer.
- Deleting does not cancel existing appointments or tell customers.
- Appointment answers contain your customers' names, email addresses and phone numbers, which your assistant and its provider then receive.
- Have your assistant ask before each change.

## Contents

- [docs/access.md](docs/access.md): sign-in, roles, permissions
- [docs/tools.md](docs/tools.md): all 25 tools
- [docs/errors.md](docs/errors.md): errors
- [llms.txt](llms.txt): index for assistants

## Zimun

- Website: <https://zimun.online>
- Terms and Conditions: <https://zimun.online/en/tc>
- Data processing agreement: <https://zimun.online/en/avv>
- Privacy Policy: <https://zimun.online/en/privacy>
- Impressum (provider details): <https://zimun.online/en/impressum>

## Licence

MIT, see [`LICENSE`](LICENSE). This covers the text and the examples in this repository, not Zimun's service, its Terms or its trademarks.
