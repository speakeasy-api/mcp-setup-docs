# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Higgsfield` in **Search MCP servers...**.
5. Open the **Higgsfield** entry.
6. Select **Add**.
7. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
8. Select **Add to Project**. If the dialog offers a **Guardrails** step, select **Skip for now**.
9. After **Server added successfully** appears, select **Configure MCP settings**. If identity setup did not finish, select **Finish setup** instead.

When it adds the server, Speakeasy discovers Higgsfield's identity provider and registers a client automatically. There is no **Client ID** or secret to paste. If that cannot complete, the server is kept **Disabled** and the result says to finish setup in **Settings > Identity**.

<!-- screenshot: the Higgsfield catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find the **Identity** section. It normally shows **User Identity** with the `https://higgsfield.ai/_clerk` provider and **Auto-Configure** already set; skip to step 5.

1. Select **User Identity**.
2. Under **Choose an identity provider**, confirm the preselected provider is `https://higgsfield.ai/_clerk`. A provider that does not exist yet shows **Will be created**.
3. Keep **Auto-Configure** selected.
4. Select **Save**.
5. If the server shows **Disabled**, open **Settings > Danger Zone > Server Availability** and turn on **Enable MCP server** so it shows **Enabled**.

The first time each person uses the server, they sign in with their Higgsfield account and complete Higgsfield's on-screen authorization prompts.

<!-- screenshot: Settings > Identity with User Identity selected, the higgsfield.ai/_clerk provider, and Auto-Configure; values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Higgsfield's MCP documentation](https://higgsfield.ai/mcp).
