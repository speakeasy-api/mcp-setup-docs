# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Cloudflare`.
5. Open the **Cloudflare** entry for `https://mcp.cloudflare.com/mcp`.
6. Select **Add**. If **Select endpoints to include** appears, keep `https://mcp.cloudflare.com/mcp` selected, then select **Continue**.
7. In the **Add to Project** dialog, under **Identity**, keep **User identity** selected.
8. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
9. If the server is added but remains disabled because identity setup did not finish, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project** appears, select **View server**.

When it adds the server, Speakeasy discovers Cloudflare's authorization server and configures automatic client registration. There is no **Client ID** or secret to paste.

<!-- screenshot: the Cloudflare catalog entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the Cloudflare credential while adding the server. It should use **Each person's own account**, authorization server `https://mcp.cloudflare.com`, **Client ID Metadata Document (CIMD)**, and scopes `user:read account:read`. A matching **Dynamic Client Registration (DCR)** credential also works. There is no client ID or secret to enter.

If automatic setup did not finish, ask a Speakeasy organization administrator to complete these steps. Project write access lets you add the server, but only an organization administrator can turn on or add a credential.

1. Open **Settings > Sign-in > Credentials**.
2. Find a credential that matches the Cloudflare server and `https://mcp.cloudflare.com`, using either **Client ID Metadata Document (CIMD)** or **Dynamic Client Registration (DCR)**.
3. If a match is enabled, skip to step 9. If the match is disabled, select **Turn on**, then skip to step 9.
4. Only if there is no matching CIMD or DCR credential, select **Add credential**.
5. Choose **Each person's own account**, then **New from scratch**.
6. Confirm the authorization server is `https://mcp.cloudflare.com`.
7. Choose **Client ID Metadata Document (CIMD)** and enter `user:read account:read` in **Scopes**. No client ID or secret is required.
8. Finish adding the credential.
9. If the server is still disabled, open **Settings > General > Availability**.
10. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, they sign in with their Cloudflare account and select the Cloudflare permissions to grant to the agent.

<!-- screenshot: Sign-in > Credentials showing the Cloudflare credential, values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Cloudflare's MCP documentation](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/).
