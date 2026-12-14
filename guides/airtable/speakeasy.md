# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.

If an **Airtable** entry is available:

1. Choose **From the catalog**.
2. On **MCP Catalog**, enter `Airtable` in **Search MCP servers...**.
3. Open the Airtable entry and select **Add**.
4. In **Add to Project**, under **Identity**, keep **User identity** selected.
5. Select **Add to Project**. With **User identity**, the catalogue opens **Setup** directly.
6. If **Guardrails** appears, select **Continue**, then **Skip**.

When the Airtable guided setup is available:

1. Review **Setup plan**, then continue to **Allow the integration**.
2. If your Airtable organization restricts third-party integrations, copy the **Client ID** shown and ask an Airtable administrator to [allow the integration](external.md#allow-restricted-integration). If it is not restricted, continue without changing an integration policy.
3. Continue to **Connect and test**. Under **Airtable sign-in**, select **Sign in**, complete Airtable's individual consent in the browser, and select the bases, apps, and workspaces to connect.
4. Back in **Setup**, select **Test connection**. A successful test shows **Passed**.

If the guided setup is not available and **Added to your project** appears, select **View server**, then continue with [Connect your credentials](#connect-speakeasy-credentials).

If Airtable is not in the catalog, use its hosted remote:

1. Choose **Hosted remotely**.
2. On **New remote MCP server**, enter this **MCP server URL**:

   ```text
   https://mcp.airtable.com/mcp
   ```

3. Select **Verify connectivity**.
4. Under **Identity**, keep **User identity** selected.
5. Select **Save**.
6. If **Guardrails** appears, select **Continue**, then **Skip**.
7. When **Added to your project** appears, select **View server**.

<!-- screenshot: Add MCP server showing the Airtable catalogue path or Hosted remotely with the Airtable URL and User identity; no credentials visible -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings**, then select **Sign-in > Credentials**.

- If a matching enabled Airtable DCR credential exists, keep it. If Setup flags an older CIMD credential, turn that credential off, then enable a matching DCR credential.
- If no matching DCR credential exists, select **Add credential > Each person’s own account > New from scratch > Dynamic Client Registration (DCR)**. Alternatively, reuse a compatible existing Airtable DCR registration. There is no client secret to paste for DCR.

If the server is unavailable, open **Settings > General**. Under **Availability**, select **Enabled**, then select **Save**. Select **Continue** if prompted. Return to **Setup** to finish sign-in and test the connection.

The first time each person uses the server, Airtable opens in their browser. They must sign in, approve the individual connection, and choose the bases, apps, and workspaces to connect. Their existing Airtable permissions still limit every action.

If connection fails:

- **Authentication required** with no tools means the browser login was not finished. Start the connection again and complete Airtable sign-in and authorization. For a previously disconnected integration, reconnect and reauthorize it.
- An organization-blocked integration needs an administrator to [allow the specific client](external.md#allow-restricted-integration).
- If a base is missing after sign-in, first sign in again and confirm that it was selected during Airtable consent. If it cannot be selected, ask a base owner for [the appropriate base or interface access](external.md#confirm-airtable-access). Allowlisting the integration does not grant data access.

After connecting, each user can change the selected resources in Airtable from their user profile under **Integrations > Third-party integrations**.

<!-- screenshot: Settings > Sign-in > Credentials with a matching enabled Airtable DCR credential; client ID redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Airtable's MCP documentation](https://support.airtable.com/articles/9897799762-using-the-airtable-mcp-server).
