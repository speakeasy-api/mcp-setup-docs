# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.

If an **Airtable** entry is available:

1. Choose **From the catalog**.
2. On **MCP Catalog**, enter `Airtable` in **Search MCP servers...**.
3. Open the Airtable entry and select **Add**.
4. In **Add to Project**, under **Identity**, keep **User Identity** selected.
5. Select **Add to Project**.
6. If a **Guardrails** step appears, select **Skip for now** or finish its configuration.
7. When **Server added successfully** appears, select **Configure MCP settings**. If the result instead reads **Added, but disabled until identity is set up.**, select **Finish setup**.

If Airtable is not in the catalog, use its hosted remote:

1. Choose **Hosted remotely**.
2. On **New remote MCP server**, enter this **MCP server URL**:

   ```text
   https://mcp.airtable.com/mcp
   ```

3. Leave **User session issuer** at its default.
4. Select **Verify connectivity**.
5. Under **Identity**, keep **User Identity** selected.
6. Leave **Guardrails** off.
7. Select **Save**. This opens the server's **Overview** page.

<!-- screenshot: Add MCP server showing the Airtable catalogue path or Hosted remotely with the Airtable URL and User Identity; no credentials visible -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find **Identity**. Select **User Identity**, then confirm the identity provider is `https://airtable.com/oauth2/v1`. If a different provider is selected, open the provider picker, search for `airtable.com`, and choose that exact issuer.

Under the provider:

- If **Existing client** is preselected, keep it and choose the existing Airtable client under **Client**. This reuses its stored registration and scopes; do not enter credentials again.
- If there is no existing Airtable client, select **Auto-Configure**. Open **Advanced**, set **Registration method** to **DCR**, and select **Save**. There is no client ID or secret to paste.

If the server shows **Disabled**, open **Settings > Danger Zone > Server Availability**. Turn on **Enable MCP server** so it shows **Enabled**.

The first time each person uses the server, Airtable opens in their browser. They must sign in, approve the individual connection, and choose the bases, apps, and workspaces to connect. Their existing Airtable permissions still limit every action.

If connection fails:

- **Authentication required** with no tools means the browser login was not finished. Start the connection again and complete Airtable sign-in and authorization. For a previously disconnected integration, reconnect and reauthorize it.
- An organization-blocked integration needs an administrator to [allow the specific client](external.md#allow-restricted-integration).
- A base that is absent from the resource chooser or unavailable after sign-in needs [base-level access](external.md#confirm-airtable-access). It is not fixed by allowlisting the integration.

After connecting, each user can change the selected resources in Airtable from their user profile under **Integrations > Third-party integrations**.

<!-- screenshot: Settings > Identity with User Identity, the airtable.com/oauth2/v1 provider, and DCR under Auto-Configure; values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Airtable's MCP documentation](https://support.airtable.com/articles/9897799762-using-the-airtable-mcp-server).
