# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.

If an **August** catalog entry is listed for the URL below, follow these steps:

```text
https://mcp.getaugust.ai/mcp
```

1. Choose **From the catalog**.
2. On the **MCP Catalog** page, enter `August` in **Search MCP servers...**.
3. Open the **August** entry.
4. Select **Add**.
5. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
6. Select **Add to Project**.
7. If the dialog offers a **Guardrails** step, select **Skip for now**.
8. After **Server added successfully** appears, select **Configure MCP settings**. If identity setup did not finish, select **Finish setup** instead.

If it is not listed, use the custom remote path:

1. Choose **Hosted remotely**.
2. On **New remote MCP server**, paste this value into **MCP server URL**:

   ```
   https://mcp.getaugust.ai/mcp
   ```

3. Leave **User session issuer** at its default.
4. Select **Verify connectivity**.
5. Under **Identity**, keep **User Identity** selected.
6. Leave **Guardrails** off.
7. Select **Save**. This opens the server's **Overview** page.

When it adds the server, Speakeasy discovers August's identity provider and configures the client automatically. There is no **Client ID** or secret to paste. If that cannot complete, the server is kept **Disabled** and the result says to finish setup in **Settings > Identity**; on the catalog path it reads "Added, but disabled until identity is set up." with **Finish setup**.

<!-- screenshot: the Add MCP server choices, or the August catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find the **Identity** section. It normally shows **User Identity** with the provider from step 2 below and **Auto-Configure** already set; skip to step 8.

1. Select **User Identity**.
2. Under **Choose an identity provider**, confirm the preselected provider is this issuer:

   ```text
   https://login.getaugust.ai
   ```

   A provider that does not exist yet shows **Will be created**.
3. If a different provider is selected, open the picker.
4. Enter `login.getaugust.ai` in **Search identity providers…**.
5. Choose the issuer from step 2.
6. Keep **Auto-Configure** selected.
7. Select **Save**.
8. If the server shows **Disabled**, open **Settings > Danger Zone > Server Availability**.
9. Turn on **Enable MCP server** so it shows **Enabled**.

The first time each person uses the server, they sign in with their August account. They can access the Digital Twins available to that account.

<!-- screenshot: Settings > Identity with User Identity selected, the login.getaugust.ai provider, and Auto-Configure; values redacted -->

This guide covers setup only. For supported clients and usage examples, see [August's MCP installation guide](https://www.getaugust.ai/blog/install-mcp).
