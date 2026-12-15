# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Wiz`.
5. Open the **Wiz** entry for this URL:

   ```text
   https://mcp.app.wiz.io
   ```

6. Select **Add**. If **Select endpoints to include** appears, keep that URL selected, then select **Continue**.
7. In the **Add to Project** dialog, under **Identity**, keep **User identity** selected.
8. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
9. If the server was added but kept disabled pending identity setup, select **Finish setup** to open **Settings**. Otherwise, after **Added to your project** appears, select **View server**.

When it adds the server, Speakeasy discovers Wiz's authorization server and configures dynamic client registration. There is no **Client ID** or secret to paste.

<!-- screenshot: the Wiz catalog entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the Wiz credential while adding the server. It should use **Each person's own account**, **Dynamic Client Registration (DCR)**, and this authorization server:

```text
https://mcp.app.wiz.io
```

There is no client ID or secret to enter.

If automatic setup did not finish:

1. Open **Settings > Sign-in > Credentials**.
2. Find the credential that matches the Wiz server, that authorization server, and **Dynamic Client Registration (DCR)**.
3. Keep an enabled match. If the match is disabled, select **Turn on**.
4. If there is no match, select **Add credential**.
5. Choose **Each person's own account**, then **New from scratch**.
6. Confirm the authorization server is the one shown above.
7. Choose **Dynamic Client Registration (DCR)**, then finish adding the credential.
8. If the server is still disabled, open **Settings > General > Availability**.
9. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, Wiz opens in their browser. Sign in and select the intended Wiz tenant if prompted. Authorize `read:all`; if `offline_access` appears, keep it selected so Speakeasy can refresh the connection without requiring another sign-in. Leave `create:penetration_test_findings` unselected. The connection uses that person's Wiz role and Project access.

To verify read-only access, use an MCP client connected through Speakeasy and ask Wiz to list the issues visible to you. Confirm that it returns issues from the expected Projects. Listing issues reads data and does not change Wiz; do not call a create or update tool as part of verification.

<!-- screenshot: Settings > Sign-in > Credentials showing the configured Wiz credential; values redacted -->

This guide covers setup only. For anything beyond it — tool behavior, session lifetime, other Wiz environments, or service-account authentication — see [Connect to the Remote Wiz MCP Server](https://docs.wiz.io/docs/connect-remote-wiz-mcp-server).
