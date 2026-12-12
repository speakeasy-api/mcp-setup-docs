# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.

Use the catalog path first:

1. Choose **From the catalog**.
2. On the **MCP Catalog** page, enter `Clay` in **Search MCP servers...**.
3. Open the **Clay** entry.
4. Select **Add**.
5. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
6. Select **Add to Project**. If the button reads **Continue**, select it, then select **Skip** on the **Guardrails** step.
7. After **Server added successfully** appears, select **Configure MCP settings**. If identity setup did not finish, select **Finish setup** instead.

If the **Clay** catalog entry is not listed, use the hosted-remote path:

1. Return to **Add MCP server** and choose **Hosted remotely**.
2. On **New remote MCP server**, paste this value into **MCP server URL**:

   ```
   https://api.clay.com/v3/mcp
   ```

3. Leave **User session issuer** at its default, then select **Verify connectivity**.
4. Under **Identity**, keep **User Identity** selected.
5. Leave **Guardrails** off, then select **Save** to open the server's **Overview** page.

Speakeasy discovers Clay's authorization server and registers a client automatically. Clay does not require prior approval, and there is no **Client ID** or secret to paste.

<!-- screenshot: Clay catalog entry in Add to Project with User Identity selected, or New remote MCP server with the Clay URL -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings**, select **Sign-in**, and find **Credentials**. If a matching Clay credential already appears and is enabled, leave it in place and continue to step 4. Reusing it also reuses the registered client instead of registering again.

1. If no matching enabled Clay credential appears, select **Add credential**.
2. Choose **Each person's own account**.
3. Confirm that the sign-in uses the detected `api.clay.com` authorization server, then select **Add credential**.
4. If the server shows **Disabled**, open **Settings > General > Availability**.
5. Select **Enabled**, then select **Save**. Select **Continue** if a confirmation appears.

Clay limits client registration per source IP to a burst of four requests, with ten requests refilling per hour. If registration returns `429`, wait for the duration in `Retry-After`, then retry with the same server and credential setup. Do not remove an existing Clay credential or recreate the server to retry.

The first time each person uses the server, they sign in with their own Clay account and complete Clay's authorization prompts. The account must be a member of the Clay workspace.

<!-- screenshot: Settings > Sign-in > Credentials showing the enabled Clay credential; values redacted -->

This guide covers setup only. For anything beyond it, see [Clay's MCP connection guide](https://university.clay.com/docs/connect-to-clay-mcp).
