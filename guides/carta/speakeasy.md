# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open the **Add MCP server** page.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Carta` in **Search MCP servers...**.
5. Open the **Carta** entry.
6. Select **Add**.
7. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
8. Select **Add to Project**. If the dialog offers a **Guardrails** step, select **Skip for now**.
9. After **Server added successfully**, select **Configure MCP settings**.

Speakeasy discovers Carta's Authorization Server and configures a Client
automatically. There is no **Client ID** or secret to paste. If setup cannot
complete, the server remains **Disabled** until you finish identity setup.

<!-- screenshot: the Carta catalog entry with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find **Identity**. It normally shows **User
Identity** with the Authorization Server from step 2 below and
**Auto-Configure** already selected; if it does, skip to step 5.

1. Select **User Identity**.
2. Under **Choose an identity provider**, confirm the preselected provider is this issuer:

   ```text
   https://mcp.app.carta.com/
   ```

   A provider that does not exist yet shows **Will be created**.
3. Keep **Auto-Configure** selected.
4. Select **Save**.
5. If the server shows **Disabled**, open **Settings > Danger Zone > Server Availability** and turn on **Enable MCP server** so it shows **Enabled**.

When a person first uses the server, they sign in with their own Carta account
and approve Carta's authorization prompts. The tools and data available depend
on that person's Carta products and permissions.

This guide covers setup only. For anything beyond it — billing, tool behavior,
limits — see [Carta's MCP documentation](https://docs.carta.com/api-platform/guides/guides/claude-mcp-setup/).
