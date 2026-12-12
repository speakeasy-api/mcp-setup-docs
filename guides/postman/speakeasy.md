# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.

If a **Postman** catalog entry is listed:

1. Choose **From the catalog**.
2. On the **MCP Catalog** page, enter `Postman` in **Search MCP servers...**.
3. Open the **Postman** entry and select **Add**.
4. In **Select endpoints to include**, keep **US · Minimal (recommended)** selected for the smallest initial toolset. Select **US · Full** only if users need every available Postman API tool.
5. Continue to **Add to Project** and, under **Identity**, keep **User Identity** selected.
6. Select **Add to Project**. If the dialog offers a **Guardrails** step, select **Skip for now**.
7. Open the created Postman server from the result.

If it is not listed, use the hosted remote path:

1. Choose **Hosted remotely**.
2. On **New remote MCP server**, paste the US Minimal endpoint into **MCP server URL**:

   ```
   https://mcp.postman.com/minimal
   ```

   To deliberately choose the broader US Full toolset instead, paste `https://mcp.postman.com/mcp`.
3. Select **Verify connectivity**.
4. Under **Identity**, keep **User Identity** selected.
5. Select **Save**. This opens the server's **Overview** page.

Do not use an `mcp.eu.postman.com` URL in this flow. EU requires a separate API-key bearer setup that this guide and catalogue entry do not represent.

When it adds the server, Speakeasy discovers Postman's identity provider and registers a client automatically. There is no **Client ID**, client secret, or API key to paste. If that cannot complete, the server is kept **Disabled** and the result directs you to finish setup in **Settings > Identity**.

<!-- screenshot: the Postman catalog endpoint chooser with US Minimal selected and US Full unselected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find the **Identity** section. It normally shows **User Identity** with the `https://mcp.postman.com` provider and **Auto-Configure** already set; skip to step 5.

1. Select **User Identity**.
2. Confirm the preselected provider is `https://mcp.postman.com`. A provider that does not exist yet shows **Will be created**. If a different provider is selected, open the picker, search for `mcp.postman.com` in **Search authorization servers…**, and choose it.
3. Keep **Auto-Configure** selected.
4. Select **Save**.
5. If the server shows **Disabled**, open **Settings > Danger Zone > Server Availability** and turn on **Enable MCP server** so it shows **Enabled**.

The first time each person uses the server, they sign in with an existing Postman account and authorize access. If they previously authorized the connection, reuse that account rather than creating another account or API key. They can only reach what their Postman account already can.

<!-- screenshot: Settings > Identity with User Identity, the mcp.postman.com provider, and Auto-Configure; values redacted -->

This guide covers setup only. See [Postman's MCP server documentation](https://learning.postman.com/docs/reference/postman-api/postman-mcp-server/overview/) for tool behavior and service details.
