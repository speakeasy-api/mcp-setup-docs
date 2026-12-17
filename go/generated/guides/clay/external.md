---
setup_version: 1
---

# Clay

A Clay administrator must allow dynamically registered MCP clients before you add the server. Each person who connects must be a member of the Clay workspace and signs in with their own Clay account. You do not create an OAuth client or copy client credentials from Clay.

### Allow the Speakeasy client {#allow-speakeasy-client}

1. Open [Clay](https://app.clay.com). From the workspace homepage sidebar, select **Agent users**.
2. Open **Allowed MCP clients**.
3. Find **Unknown** with the description **Use this for any other MCP client not listed above**.
4. Enable **Unknown**.

Keep **Unknown** enabled while the Clay server is in use. Clay checks this setting each time it issues a token, so disabling it blocks new sign-ins and token refreshes for the Speakeasy connection.

<!-- screenshot: Agent users > Allowed MCP clients with Unknown enabled; workspace details redacted -->
