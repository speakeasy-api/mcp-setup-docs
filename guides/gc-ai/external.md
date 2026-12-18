---
setup_version: 1
---

# Connect GC AI to Speakeasy

Each person needs a GC AI account with access to the files, projects, playbooks, and other resources they intend to use. The MCP server is available only on paid GC AI plans; trial users and users without a plan see an upgrade page when they connect. Separately, a GC AI organization admin must enable the MCP server under **Settings > API** before tools can run. Users can add the server and sign in before admin enablement. You do not create an OAuth app or copy client credentials from GC AI.

## Choose a setup method

- [**Guided setup (recommended)**](speakeasy.md#guided-setup) walks you through the GC AI prerequisite, sign-in, and connection test.
- **Manual setup**. First [enable MCP in GC AI](#enable-mcp-in-gc-ai), then [add the server in Speakeasy](speakeasy.md#add-server-in-speakeasy).

### Enable MCP in GC AI {#enable-mcp-in-gc-ai}

1. Sign in to GC AI as an organization admin.
2. Open **Settings** and select **API**.
3. Turn on the MCP server for the organization.

If MCP is not enabled, users can still add the server and sign in, but its tools tell them to ask an administrator. After an administrator turns on MCP, the same connection begins working without reconnecting.

<!-- screenshot: GC AI Settings > API with the MCP server setting visible; exclude account details and unrelated organization settings -->
