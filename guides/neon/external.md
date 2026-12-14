---
setup_version: 1
---

# Neon

Neon's hosted MCP server uses each person's existing Neon account. The catalogue connection opens Neon in a browser for OAuth sign-in, so you don't need to create an API key or register a Neon application.

## Prepare safe access

Before connecting, prepare a disposable Neon project used only for development or testing. Keep production and sensitive data out of it. Each person who connects needs a Neon account that can access that project.

Neon's MCP server can manage projects, branches, databases, and other resources when granted broad access. During browser authorization, choose Neon's read-only scope or equivalent read-only option. Read-only authorization keeps inspection tools available while preventing writes. Each person's existing Neon permissions still limit which resources they can reach.

If the disposable project uses [Neon IP Allow](https://neon.com/docs/ai/neon-mcp-server#allowlist-ip-addresses), add the hosted MCP server addresses listed by Neon before testing database-facing tools.

For stricter project, tool-category, Postgres-role, or secret-result restrictions, see [Neon's access-control documentation](https://neon.com/docs/ai/neon-mcp-server#access-control). Those optional URL-based configurations require a separately configured hosted remote; this catalogue guide uses Neon's fixed OAuth endpoint and read-only authorization choice.
