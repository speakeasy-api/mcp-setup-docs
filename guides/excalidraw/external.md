---
setup_version: 1
---

# Connect Excalidraw

Excalidraw's hosted MCP App accepted initialization and tool listing without upstream credentials. Excalidraw documents no provider setup before connecting the hosted server.

### Confirm the hosted Excalidraw server {#confirm-hosted-excalidraw-server}

Use this fixed hosted URL:

```text
https://mcp.excalidraw.com/mcp
```

The same address without `/mcp` redirects to the same server, so do not add both.

Interactive diagrams require a client that supports [MCP Apps](https://modelcontextprotocol.io/docs/extensions/apps). Adding the server gives the Speakeasy MCP Gateway access to its tools; it does not establish that the Speakeasy dashboard or gateway renders the interactive interface.

<!-- screenshot-exception: there is no provider console or meaningful visual state for this public-URL confirmation -->
