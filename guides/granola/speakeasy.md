# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Granola` in **Search MCP servers...**.
5. Open the **Granola** entry for this URL:

   ```text
   https://mcp.granola.ai/mcp
   ```

6. Select **Add**. If **Select endpoints to include** appears, keep that URL selected, then select **Continue**.
7. In the **Add to Project** dialog, under **Identity**, keep **User identity** selected.
8. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
9. If the server is added but the row says **Added, but disabled until identity is set up**, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project** appears, select **View server**.

When it adds the server, Speakeasy discovers Granola's authorization server and configures automatic client registration. There is no **Client ID** or secret to paste.

<!-- screenshot: the Granola catalog entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the Granola credential while adding the server. It should use **Each person's own account**, **Dynamic Client Registration (DCR)**, scope `mcp`, and this authorization server:

```text
https://mcp-auth.granola.ai
```

There is no client ID or secret to enter.

If automatic setup did not finish:

1. Open **Settings > Sign-in > Credentials**.
2. Find the credential that matches the Granola server, that authorization server, and **Dynamic Client Registration (DCR)**.
3. Keep an enabled match. If the match is disabled, select **Turn on**.
4. If there is no match, select **Add credential**.
5. Choose **Each person's own account**, then **New from scratch**.
6. Confirm the authorization server is the one shown above.
7. Choose **Dynamic Client Registration (DCR)** and confirm the scope is `mcp`. No client ID or secret is required.
8. Finish adding the credential.
9. If the server is still disabled, open **Settings > General > Availability**.
10. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, they sign in with their Granola account. Granola uses that person's active workspace, and their plan and workspace permissions determine which notes and tools they can access.

<!-- screenshot: Sign-in > Credentials showing the Granola credential, values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Granola's MCP documentation](https://docs.granola.ai/help-center/sharing/integrations/mcp).
