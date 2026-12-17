# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, find **Atlassian** using **Search MCP servers...**.
5. Open the Atlassian entry and click **Add**. This opens the **Add to Project** dialog.
6. Under **Identity**, select **User identity**.
7. Click **Add to Project**. If the button reads **Continue** instead, click it to open the **Guardrails** step, then click **Skip**, or configure the guardrail and click **Add to Project**.
8. After installation:
   - If the dialog shows **Added to your project**, click **View server** to open the server.
   - If the row says **Added, but disabled until identity is set up**, click **Finish setup**. This opens the server's settings; continue to [Connect your credentials](#connect-speakeasy-credentials).

After you add the server, Speakeasy discovers Atlassian's Authorization Server and registers a client automatically. When that works, the server is ready. When it cannot, the server is kept **Disabled** and the result says to finish setup in **Settings > Sign-in > Credentials**.

<!-- screenshot: Atlassian's catalog entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings > Sign-in > Credentials**. Check the credential list first. If it already includes an **Each person's own account** credential, keep it. Otherwise:

1. Click **Add credential**.
2. Select **Each person's own account**.
3. Keep the Atlassian sign-in settings Speakeasy discovers from the remote server. There is no **Client ID** or secret to paste.
4. Click **Add credential**.

If the server is **Disabled**, open **Settings > General > Availability**, select **Enabled**, click **Save**, and then click **Continue**.

If Speakeasy does not discover an Authorization Server, confirm the remote URL is `https://mcp.atlassian.com/v2/mcp` before retrying setup. If the picker shows multiple Authorization Servers, use the one whose issuer matches `authorization_servers` in [Atlassian's OAuth discovery metadata](https://mcp.atlassian.com/.well-known/oauth-protected-resource/v2/mcp). A matching hostname alone is not enough.

When a person first uses the server, Atlassian prompts them in the browser:

1. Sign in with the intended Atlassian account.
2. Authorize the intended Atlassian Cloud site.
3. Enable the intended Atlassian apps.

If organization policy rejects the flow, complete [Allow the Speakeasy OAuth domain](external.md#allow-speakeasy-domain), then retry the connection.

<!-- screenshot: Settings > Sign-in > Credentials showing an existing Each person's own account credential, or Add a credential with Each person's own account selected -->

### Upgrade an existing v1 installation {#upgrade-existing-v1-installation}

The catalogue update keeps version 1.0.0 available, so it does not change an existing v1 installation automatically. Because v2 advertises new sign-in metadata as well as a new URL, the Control Plane does not upgrade it in place. To migrate:

1. Keep the v1 installation in place. If its **Overview** page shows an **Upgrade available** banner, use **Open the catalog** to find version 2.0.0.
2. Add Atlassian v2 from the catalog using [Add the server in Speakeasy](#add-server-in-speakeasy).
3. Ask each person to sign in to the new installation and confirm that they can use the expected tools.
4. Review toolsets and tool policies against the v2 tool list. Atlassian's base v2 endpoint groups some operations behind shared discovery and execute tools, so confirm that existing policies still restrict the intended actions.
5. Move clients and toolsets to v2, then remove the v1 installation only after the new connection and policies work as intended.

Atlassian says incompatible clients may need to clear cached client IDs or OAuth discovery credentials when v1 begins exposing v2 tools on March 1, 2027. Adding a new catalog installation creates fresh v2 OAuth state instead.

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Atlassian's MCP documentation](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/).
