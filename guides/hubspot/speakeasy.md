# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open the **Add MCP server** page.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, use **Search MCP servers...** to find
   **HubSpot**.
5. Open the **HubSpot** entry.
6. Click **Add**.
7. In the **Add to Project** dialog, under **Identity**, select **User Identity**. The dialog preselects **No Identity** for HubSpot.
8. Click **Add to Project**. If the dialog offers a **Guardrails** step, click **Skip for now**.
9. If the server was added but kept disabled, click **Finish setup** to open its **Settings**. Otherwise, after **Added to your project** appears, click **View server**.

HubSpot needs a client registered by hand, so the server can remain **Disabled** until an organization admin adds its credentials.

<!-- screenshot: the HubSpot catalog entry with the Identity choice set to User Identity -->

### Connect your credentials {#connect-speakeasy-credentials}

An organization admin opens the server's **Settings > Sign-in > Credentials**. Keep an enabled **Each person's own account** credential that uses `https://mcp.hubspot.com` and the HubSpot connector created for Speakeasy. Select **Turn on** for a disabled matching credential. If no matching credential exists:

1. Select **Add credential**.
2. Choose **Each person's own account**.
3. Choose **New from scratch**.
4. Confirm the authorization server is `https://mcp.hubspot.com`.
5. In **Client ID**, paste the **Client ID** copied in
   [Copy the client credentials](external.md#copy-client-credentials).
6. In **Client secret**, paste the **Client secret** copied in
   [Copy the client credentials](external.md#copy-client-credentials). HubSpot requires the secret.
7. Leave **Scopes** blank. HubSpot determines scopes automatically and advertises none, so a blank field requests nothing extra.
8. Confirm the displayed **Redirect URI** matches `{{ gram.oauth.callback_url }}`, then add the credential.
9. If the server is disabled, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted.

When a person first uses the server, HubSpot authorization opens. They select the intended account, grant the permissions offered, and authorize the connection.

<!-- screenshot: Settings > Sign-in > Credentials showing the configured HubSpot credential, values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [HubSpot's MCP documentation](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server).
