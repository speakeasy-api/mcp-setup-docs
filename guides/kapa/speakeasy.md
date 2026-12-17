# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Kapa`.
5. Open the **Kapa** entry for `https://mcp.kapa.ai/mcp`.
6. Select **Add**. If **Select endpoints to include** appears, keep `https://mcp.kapa.ai/mcp` selected, then select **Continue**.
7. In the **Add to Project** dialog, under **Identity**, keep **User identity** selected.
8. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
9. If the server is added but remains disabled because identity setup did not finish, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project** appears, select **View server**.

When it adds the server, Speakeasy discovers Kapa's authorization server and configures automatic client registration. There is no **Client ID** or secret to paste.

<!-- screenshot: the Kapa catalog entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the Kapa credential while adding the server. It should use **Each person's own account**, authorization server `https://mcp.kapa.ai/mcp`, and **Dynamic Client Registration (DCR)**. Kapa advertises the `openid` scope. There is no client ID or secret to enter.

If automatic setup did not finish, ask a Speakeasy organization administrator to complete these steps. Project write access alone does not show **Turn on** or **Add credential**.

1. Open **Settings > Sign-in > Credentials**.
2. Find the credential that matches the Kapa server, `https://mcp.kapa.ai/mcp`, and **Dynamic Client Registration (DCR)**.
3. If the match is enabled, keep it and continue to step 9. If the match is disabled, select **Turn on**, then continue to step 9.
4. If there is no match, select **Add credential**.
5. Choose **Each person's own account**, then **New from scratch**.
6. Confirm the authorization server is `https://mcp.kapa.ai/mcp`.
7. Choose **Dynamic Client Registration (DCR)** and leave **Scopes** empty so Speakeasy requests the scope advertised by Kapa at sign-in. No client ID or secret is required.
8. Select **Add credential**.
9. If the server is still disabled, open **Settings > General > Availability**.
10. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, they complete Kapa's browser consent and login. The server's tools then act with that person's Kapa project permissions.

<!-- screenshot: Sign-in > Credentials showing the Kapa credential, values redacted -->

This guide covers setup only. For supported work, limitations, and permission behavior, see Kapa's [Platform MCP server overview](https://docs.kapa.ai/platform-mcp-server) and [Platform MCP server reference](https://docs.kapa.ai/platform-mcp-server/reference).
