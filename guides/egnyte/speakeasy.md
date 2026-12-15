# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, enter `Egnyte` in **Search MCP servers...**.
5. Open the **Egnyte** entry and select **Add**.
6. In **Add to Project**, select **User Identity**.
7. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
8. If the server was added but kept disabled, select **Finish setup** to open **Settings**. Otherwise, when the dialog shows **Added to your project**, select **View server**.

Speakeasy discovers Egnyte's authorization server and registers a client automatically. There is no **Client ID** or secret to paste. If that cannot complete, the server is kept **Disabled**; select **Finish setup** to open its **Settings**.

<!-- screenshot: Egnyte's catalog entry with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the Egnyte credential while adding the server. It should use **Each person's own account**, authorization server `https://mcp-oauth.egnyte.com/egnyte-connect`, and **Client ID Metadata Document (CIMD)**. A matching **Dynamic Client Registration (DCR)** credential also works. There is no client ID or secret to enter.

If automatic setup did not finish:

1. Open **Settings > Sign-in > Credentials**.
2. Find a credential that matches the Egnyte server and `https://mcp-oauth.egnyte.com/egnyte-connect`, using either **Client ID Metadata Document (CIMD)** or **Dynamic Client Registration (DCR)**.
3. Keep an enabled match. If the match is disabled, select **Turn on**.
4. Only if there is no matching CIMD or DCR credential, select **Add credential**.
5. Choose **Each person's own account**, then **New from scratch**.
6. Confirm the Authorization Server is `https://mcp-oauth.egnyte.com/egnyte-connect`.
7. Choose **Client ID Metadata Document (CIMD)**, then finish adding the credential.
8. If the server is still disabled, open **Settings > General > Availability**.
9. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, Egnyte asks for their Egnyte domain, then their Egnyte credentials, then approval of the requested permissions. They can only reach files and folders their Egnyte account already can. If Egnyte rejects the connection, recheck [Allow Speakeasy to connect](external.md#allow-speakeasy-app).

<!-- screenshot: Settings > Sign-in > Credentials showing the configured Egnyte DCR credential; values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Egnyte's MCP documentation](https://developers.egnyte.com/integration/cfs/api-docs/remote-mcp-server).
