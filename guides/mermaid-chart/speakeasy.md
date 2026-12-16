# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Mermaid Chart` in **Search MCP servers...**.
5. Open the **Mermaid Chart** entry.
6. Select **Add**.
7. In the **Add to Project** dialog, under **Identity**, keep **User identity** selected.
8. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
9. If the server is added but the row says **Added, but disabled until identity is set up**, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project** appears, select **View server**.

Speakeasy discovers Mermaid Chart's authorization server and configures automatic client registration. There is no **Client ID** or secret to paste.

<!-- screenshot: the Mermaid Chart catalog entry in Add to Project with the HTTP endpoint and User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the Mermaid Chart credential while adding the server. It should use **Each person's own account**, the detected authorization server, and **Dynamic Client Registration (DCR)**. There is no client ID or secret to enter.

If automatic setup did not finish:

1. Open **Settings > Sign-in > Credentials**.
2. Find the credential that matches the Mermaid Chart server and **Dynamic Client Registration (DCR)**.
3. Keep an enabled match. If the match is disabled, select **Turn on**.
4. If there is no match, select **Add credential**.
5. Choose **Each person's own account**, then **New from scratch**.
6. Keep the authorization server discovered from `https://mcp.mermaid.ai/mcp`.
7. Choose **Dynamic Client Registration (DCR)**. No client ID or secret is required.
8. Finish adding the credential.
9. If the server is still disabled, open **Settings > General > Availability**.
10. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, they sign in with their Mermaid account. Their account access determines which Mermaid Chart projects and diagrams they can use.

<!-- screenshot: Sign-in > Credentials showing the Mermaid Chart credential, values redacted -->

### Verify the connection without changes {#verify-connection-without-changes}

1. Open the Mermaid Chart server's **Inspect** tab.
2. If **Sign in to see this server's tools** appears, select **Connect account** and complete the Mermaid Chart sign-in.
3. Confirm that the **Tools** list appears and includes a Mermaid Chart tool such as `list_mermaid_chart_projects`.

Loading the list sends `tools/list` and confirms that the authenticated server returns its tools. Do not execute a create, update, render, or other tool for this check.

<!-- screenshot: Inspect showing the Mermaid Chart Tools list, with account information redacted -->

This guide covers setup and read-only verification only. For anything beyond it — billing, tool behavior, limits — see [Mermaid Chart's MCP documentation](https://mermaid.ai/docs/ai/mcp-server).
