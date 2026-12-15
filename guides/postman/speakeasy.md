# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.

If a **Postman** catalog entry is listed:

1. Choose **From the catalog**.
2. On the **MCP Catalog** page, enter `Postman` in **Search MCP servers...**.
3. Open the **Postman** entry and select **Add**.
4. In **Select endpoints to include**, keep **US · Minimal (recommended)** selected for the smallest initial toolset. To use **US · Full** instead, clear **US · Minimal (recommended)** before selecting **US · Full** so you create one server rather than both.
5. Continue to **Add to Project** and, under **Identity**, keep **User Identity** selected.
6. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on the **Guardrails** step.
7. After **Added to your project** appears, select **View server**. If the server was added but held disabled until credentials are set up, select **Finish setup** instead.

If it is not listed, use the hosted remote path:

1. Choose **Hosted remotely**.
2. On **New remote MCP server**, paste the US Minimal endpoint into **MCP server URL**:

   ```
   https://mcp.postman.com/minimal
   ```

   To deliberately choose the broader US Full toolset instead, paste this URL:

   ```text
   https://mcp.postman.com/mcp
   ```

3. Select **Verify connectivity**.
4. Under **Identity**, keep **User Identity** selected.
5. Select **Save**. This opens the server's **Overview** page.

Do not use an `mcp.eu.postman.com` URL in this flow. EU requires a separate API-key bearer setup that this guide and catalogue entry do not represent.

When it adds the server, Speakeasy discovers Postman's sign-in and normally creates a credential automatically. There is no **Client ID**, client secret, or API key to paste. If that cannot complete, the server is kept **Disabled** and the result offers **Finish setup**.

<!-- screenshot: the Postman catalog endpoint chooser with US Minimal selected and US Full unselected; show that the choices are separate checkboxes -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Check for an enabled Postman credential that matches this server. If one exists, keep it and continue to step 7.
3. If a matching credential exists but is off, use its **Turn on** switch rather than creating another credential, then continue to step 7.
4. If no matching credential exists, select **Add credential**, then choose **Each person's own account**.
5. Keep the Postman sign-in detected from this server.
6. If a matching credential from an earlier Postman connection is available, choose **New from existing** and select it. Otherwise, choose **New from scratch**, then choose **Dynamic Client Registration (DCR)** so Speakeasy can register the client automatically. Select **Add credential**.
7. If the server is disabled, go to **General > Availability**, select **Enabled**, and select **Save**. If prompted to confirm the change, select **Continue**.

The first time each person uses the server, they sign in with an existing Postman account and authorize access. They can only reach what their Postman account already can.

<!-- screenshot: Settings > Sign-in > Credentials showing an enabled matching Postman credential; values redacted -->
<!-- screenshot: Settings > General > Availability with Enabled selected; values redacted -->

This guide covers setup only. See [Postman's MCP server documentation](https://learning.postman.com/docs/reference/postman-api/postman-mcp-server/overview/) for tool behavior and service details.
