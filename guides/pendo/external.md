---
setup_version: 1
---

# Set up Pendo

You need a Pendo subscription admin to enable MCP and each person who connects needs an existing Pendo user account. Pendo applies each user's existing role and permissions to MCP requests. For a read-only connection, enable only Pendo's read-only tools and leave write tools off. Your Pendo login hostname identifies which regional endpoint to use.

### Enable read-only MCP access {#enable-read-only-mcp}

1. In the top-right corner of Pendo, go to **Settings > Subscription settings**.
2. Select the **AI access** tab.
3. Turn on **Pendo MCP server (read-only tools)**.
4. Leave **Pendo MCP server (write tools)** off so no user can make changes through MCP.

MCP is enabled for the whole subscription. Pendo still limits every connected user to the data allowed by their Pendo role and permissions.

<!-- screenshot: Subscription settings > AI access showing Pendo MCP server (read-only tools) on and Pendo MCP server (write tools) off -->

### Choose the regional endpoint {#choose-pendo-region}

Match the hostname you use to sign in to Pendo:

| Region | Pendo login hostname | MCP server URL |
| --- | --- | --- |
| US | `app.pendo.io` | `https://app.pendo.io/mcp/v0/shttp` |
| US1 | `us1.app.pendo.io` | `https://us1.app.pendo.io/mcp/v0/shttp` |
| EU | `app.eu.pendo.io` | `https://app.eu.pendo.io/mcp/v0/shttp` |
| Japan | `app.jpn.pendo.io` | `https://app.jpn.pendo.io/mcp/v0/shttp` |
| Australia | `app.au.pendo.io` | `https://app.au.pendo.io/mcp/v0/shttp` |

Keep this URL for [adding the server in Speakeasy](speakeasy.md#add-server-in-speakeasy). If you manage Pendo subscriptions in more than one region, add a separate MCP server connection for each region.

<!-- screenshot-exception: The endpoint is selected from the documented login hostname; no additional Pendo console control is used. -->
