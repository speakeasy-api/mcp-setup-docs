# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Gem`.
5. Open the **Gem** entry for `https://mcp.gem.com/mcp`.
6. Select **Add**. If **Select endpoints to include** appears, keep `https://mcp.gem.com/mcp` selected, then select **Continue**.
7. In **Add to Project**, under **Identity**, keep **User identity** selected.
8. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on **Guardrails**.
9. If the server remains disabled because identity setup did not finish, select **Finish setup**. Otherwise, after **Added to your project** appears, select **View server**.

Speakeasy discovers Gem's authorization server and registers a public OAuth client automatically. There is no client ID or client secret to paste.

<!-- screenshot: the Gem catalogue entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the Gem credential while adding the server. It should use **Each person's own account**, authorization server `https://www.gem.com`, and **Dynamic Client Registration (DCR)**. Gem's metadata advertises only the public-client token endpoint authentication method `none`; confidential-client methods are not advertised. Leave **Scopes** empty so the Control Plane uses its discovered/default scope selection. Gem advertises `openid email profile`, and the Control Plane may supplement its request with `offline_access`.

If automatic setup did not finish:

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Find an enabled credential that matches the Gem server, authorization server `https://www.gem.com`, and **Dynamic Client Registration (DCR)**. Keep an enabled match. If the match is disabled, select **Turn on**.
3. If there is no match, select **Add credential**.
4. Choose **Each person's own account**, then **New from scratch**.
5. Confirm that the authorization server is `https://www.gem.com`.
6. Choose **Dynamic Client Registration (DCR)**. Do not configure a manual confidential client, enter a client secret, or choose `client_secret_basic` or `client_secret_post`; Gem's metadata does not advertise those confidential-client methods.
7. Leave **Scopes** empty so the Control Plane uses its discovered/default scope selection, then select **Add credential**.
8. If the server is still disabled, open **Settings > General > Availability**.
9. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses Gem, the browser opens Gem authorization. Sign in to the intended Gem account and choose the access level your organization has approved for the connected AI tool. GeMCP follows that person's existing Gem permissions and the organization's enabled products.

<!-- screenshot: Settings > Sign-in > Credentials showing the enabled Gem DCR credential, with values redacted -->

### Verify the available tools {#verify-gem-tools}

Ask the connected client:

> What tools are available?

Use this question to inspect current GeMCP tool availability without requesting any Gem action. Confirm that the client returns or summarizes a list of GeMCP tools. The available tools can vary with Gem's current server implementation, your organization's enabled products, and your Gem permissions, so a particular count or tool name is not required. Natural-language client behavior can vary, so this prompt is not a guarantee that no tool can be invoked.

Do not call `submit_mcp_feedback` as a test. That tool sends a report to Gem. If no Gem tools appear, confirm that you connected the intended Gem account, can access the expected data in Gem, and have organizational permission to use MCP and the selected AI tool. Disconnect and reconnect the credential if you need to change Gem accounts.

<!-- screenshot: the connected client's GeMCP tool list, with candidate, organization, and account details redacted -->

This guide covers setup only. For supported use cases, permissions, and troubleshooting, see [Gem's GeMCP setup documentation](https://help.gem.com/databases/gem-help-center/getting-started-with-gemcp) and [GeMCP FAQ](https://help.gem.com/databases/gem-help-center/gemcp-faq-and-troubleshooting).
