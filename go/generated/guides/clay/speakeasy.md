# Speakeasy setup

## Guided setup (when available) {#guided-setup}

Use this path when the **Clay** catalogue entry opens a Clay-specific **Setup** wizard. Until that wizard is available in your Speakeasy deployment, follow [Manual setup in Speakeasy](#add-server-in-speakeasy) and use **Hosted remotely** if the catalogue entry is not listed.

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**. Select **Add new**, choose **From the catalog**, find **Clay** in the **MCP Catalog**, and select **Add**. Keep **User Identity** selected. Select **Add to Project**; if the button reads **Continue**, select it, then select **Skip** on the **Guardrails** step. When the Clay-specific **Setup** wizard opens, follow these steps:

1. Review the setup plan. You need a Clay workspace administrator, or a teammate who can check the workspace setting, and each person who connects needs their own Clay account.
2. On **Allow MCP clients**, select **Open Clay**. From the Clay homepage sidebar, open **Agent users**, then **Allowed MCP clients**. Find **Unknown** and turn it on. This policy permits clients created through dynamic client registration. Keep it on: disabling it blocks both new sign-ins and token refreshes for dynamically registered clients.
3. Return to the wizard. The catalogue install automatically registers a client for the `mcp` scope, or reuses a matching enabled credential for this endpoint. It does not reuse a disabled credential or one for another endpoint. If automatic registration is not ready, select **Open identity settings**. Turn on a matching disabled Clay credential before creating another one. If no matching credential exists, follow [Connect your credentials](#connect-speakeasy-credentials) and choose **Dynamic Client Registration (DCR)**, then return to **Setup**. Before sign-in, [enable the server if needed](#enable-server).
4. Under **Clay sign-in**, select **Sign in** to open Clay in your browser. Sign in with a Clay account that belongs to the workspace and complete the authorization prompts.
5. Under **Connection test**, select **Test connection**. The test initializes the connection and lists the available tools without calling any tool.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.

Use the catalogue path first:

1. Choose **From the catalog**.
2. On the **MCP Catalog** page, enter `Clay` in **Search MCP servers...**.
3. Open the **Clay** entry and select **Add**.
4. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
5. Select **Add to Project**. If the button reads **Continue**, select it, then select **Skip** on the **Guardrails** step.
6. If the Clay-specific **Setup** wizard opens automatically, continue with [Guided setup](#guided-setup). If **Added to your project** appears instead, select **View server**.

If the **Clay** catalogue entry is not listed, use the hosted-remote path:

1. Return to **Add MCP server** and choose **Hosted remotely**.
2. On **New remote MCP server**, enter **Display name (optional)** if you want a custom name.
3. Paste this value into **MCP server URL**:

   ```
   https://api.clay.com/v3/mcp
   ```

4. Select **Verify connectivity**.
5. After verification, under **Identity**, keep **User Identity** selected.
6. Leave **Guardrails** off, then select **Save** to open the server's **Overview** page.

Speakeasy discovers Clay's authorization server and registers a client automatically for the `mcp` scope. Clay does not require prior approval, and there is no **Client ID** or secret to paste.

<!-- screenshot: Clay catalog entry in Add to Project with User Identity selected, or New remote MCP server with the Clay URL -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings**, select **Sign-in**, and find **Credentials**. If a matching Clay credential already appears and is enabled, leave it in place. Reusing it also reuses the registered client instead of registering again. If a matching credential is off, use its **Turn on** switch before creating another credential.

If no matching credential appears:

1. Select **Add credential**.
2. Choose **Each person's own account**.
3. Enter a recognizable **Name**.
4. If a matching credential from an earlier Clay sign-in is available, choose **New from existing** and select it. Otherwise, choose **New from scratch**, then choose **Dynamic Client Registration (DCR)** so Speakeasy can register the client automatically.
5. Select **Add credential**.

#### Enable the server if needed {#enable-server}

If the server shows **Disabled**, open **Settings > General > Availability**, select **Enabled**, and select **Save**. Select **Continue** if a confirmation appears. Return to **Setup** before signing in.

Clay limits client registration per source IP to a burst of four requests, with ten requests refilling per hour. If registration returns `429`, wait for the duration in `Retry-After`, then retry with the same server and credential setup. Do not remove an existing Clay credential or recreate the server to retry.

The first time each person uses the server, they sign in with their own Clay account and complete Clay's authorization prompts. The account must be a member of the Clay workspace.

<!-- screenshot: Settings > Sign-in > Credentials showing the enabled Clay credential; values redacted -->

This guide covers setup only. For anything beyond it, see [Clay's MCP connection guide](https://university.clay.com/docs/connect-to-clay-mcp).
