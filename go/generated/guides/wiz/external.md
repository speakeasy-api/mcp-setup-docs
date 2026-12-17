---
setup_version: 1
---

# Wiz

Before adding Wiz, make sure each person who will connect has a Wiz account with the role and Project access appropriate for the cloud security data they may read. A Wiz administrator, or another person allowed to change tenant AI settings, must also enable the remote MCP server.

### Enable the remote MCP server {#enable-remote-mcp-server}

1. Sign in to the Wiz portal.
2. Open **Settings > Tenant > AI Features**.
3. Enable **Remote MCP Server**.
4. Continue with [Add the server in Speakeasy](speakeasy.md#add-server-in-speakeasy).

You do not need to create a Wiz application, service account, client ID, or client secret. Speakeasy registers the OAuth client automatically. Each person signs in to Wiz the first time they use the server and authorizes access for their own account.

<!-- screenshot: Wiz Settings > Tenant > AI Features with Remote MCP Server enabled -->
