# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Grafana Cloud`.
5. Open the **Grafana Cloud** entry for `https://mcp.grafana.com/mcp`.
6. Select **Add**. If **Select endpoints to include** appears, keep `https://mcp.grafana.com/mcp` selected, then select **Continue**.
7. In **Add to Project**, under **Identity**, keep **User identity** selected.
8. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
9. If the server is added but remains disabled because identity setup did not finish, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project** appears, select **View server**.

When it adds the server, Speakeasy discovers Grafana's authorization server and configures automatic client registration. There is no API token, client ID, or client secret to paste.

<!-- screenshot: the Grafana Cloud catalog entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the Grafana Cloud credential while adding the server. It should use **Each person's own account**, authorization server `https://mcp.grafana.com/mcp`, and **Client ID Metadata Document (CIMD)**. A matching **Dynamic Client Registration (DCR)** credential also works. No client ID, client secret, or manually entered scope is required.

If automatic setup did not finish:

1. Open **Settings > Sign-in > Credentials**.
2. Find a credential that matches the Grafana Cloud server and `https://mcp.grafana.com/mcp`, using either **Client ID Metadata Document (CIMD)** or **Dynamic Client Registration (DCR)**.
3. If a match is enabled, skip to step 9. If the match is disabled, select **Turn on**, then skip to step 9.
4. Only if there is no matching credential, select **Add credential**.
5. Choose **Each person's own account**, then **New from scratch**.
6. Confirm the authorization server is `https://mcp.grafana.com/mcp`.
7. Choose **Client ID Metadata Document (CIMD)** and leave **Scopes** empty. No client ID or client secret is required.
8. Finish adding the credential.
9. If the server is still disabled, open **Settings > General > Availability**.
10. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, Grafana opens in their browser. Enter the Grafana Cloud stack URL when prompted, sign in, and review the consent page. Grant the lowest access level and only the tool areas the agent needs. For read-only access, leave **Read access** selected and clear **Write access** and **Query any data source**, then select **Allow access**.

<!-- screenshot: Sign-in > Credentials showing the enabled Grafana Cloud CIMD credential, with account information redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Grafana's MCP documentation](https://grafana.com/docs/grafana-cloud/ai-tools/mcp-servers/cloud-mcp/).
