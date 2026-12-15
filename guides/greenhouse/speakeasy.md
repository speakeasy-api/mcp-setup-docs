# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Use Greenhouse's guided setup to approve the client redirect URL pattern, finish automatic client setup, sign in, and verify the connection without invoking a Greenhouse tool.

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**. Select **Add new**, choose **From the catalog**, find **Greenhouse** in the **MCP Catalog**, and select **Add**. Keep **User identity** selected. Select **Add to Project**; if the button reads **Continue**, select it, then select **Skip** on the **Guardrails** step. In the Greenhouse-specific **Setup** wizard:

1. Review the prerequisites. The organization must use Greenhouse Recruiting Core, Plus, or Pro, and a Greenhouse Site Admin must complete the organization steps.
2. Under **Add MCP client**, copy the entire **Redirect URL pattern** shown by the wizard. Select **Open Greenhouse setup instructions**, then follow [Approve the Speakeasy client](external.md#approve-speakeasy-client) and [Review MCP scopes](external.md#review-mcp-scopes).
3. Return to the wizard. Speakeasy finishes automatic client setup or reuses the matching enabled credential. There is no client ID or client secret to paste.
4. Under **Greenhouse sign-in**, select **Sign in**. Use the email address tied to your Greenhouse Recruiting account, review the requested access, and authorize the connection.
5. Under **Connection test**, select **Test connection**. The test initializes the MCP session and lists available tools without calling a tool. A successful result includes the number of tools allowed by the organization's scopes and your Greenhouse permissions.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Greenhouse` in **Search MCP servers...**.
5. Open the **Greenhouse** entry and select **Add**.
6. In **Add to Project**, keep **User identity** selected.
7. Select **Add to Project**. If the button reads **Continue**, select it, then select **Skip** on the **Guardrails** step.
8. When the Greenhouse-specific **Setup** wizard opens, continue with [Guided setup](#guided-setup). If the generic completion dialog appears instead, select **View server**, then continue with [Connect your credentials](#connect-speakeasy-credentials).

Speakeasy discovers Greenhouse's authorization server and registers a public OAuth client automatically. There is no client ID or secret to paste. Greenhouse still requires a Site Admin to approve the callback under **Dev Center > MCP Access > Clients** before sign-in can finish.

<!-- screenshot: Greenhouse's catalogue entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Before connecting, complete [Approve the Speakeasy client](external.md#approve-speakeasy-client) and [Review MCP scopes](external.md#review-mcp-scopes).

Open the server's **Settings**, select **Sign-in**, and find **Credentials**. If an enabled Greenhouse credential already appears, leave it in place.

1. If no enabled Greenhouse credential appears, select **Add credential**.
2. Choose **Each person's own account**.
3. Enter a recognizable **Name**.
4. Under **Sign-in**, choose **New from scratch**, then choose **Dynamic Client Registration (DCR)**. Confirm the authorization server is this issuer:

   ```text
   https://auth.greenhouse.io
   ```

5. Select **Add credential**.
6. If the server is **Disabled**, open **Settings > General > Availability**, select **Enabled**, and select **Save**. Select **Continue** if prompted.
7. Return to **Setup** and select **Sign in**. Use the email address tied to your Greenhouse Recruiting account, review the requested access, and authorize the connection.
8. Select **Test connection**. The test initializes the MCP session and lists available tools without invoking a tool.

If sign-in reports a redirect URL error, ask a Greenhouse Site Admin to confirm that the Speakeasy client and callback pattern are still present under **Dev Center > MCP Access > Clients**. If expected tools are missing on the first connection, ask the Site Admin to review **Dev Center > MCP Access**.

<!-- screenshot: Settings > Sign-in showing an enabled Greenhouse DCR credential; values and organization details redacted -->

This guide covers setup only. For eligibility, scope behavior, and troubleshooting, see [Greenhouse's MCP documentation](https://support.greenhouse.io/hc/en-us/articles/52090956642075-Greenhouse-MCP).
