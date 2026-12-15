# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.

Choose **Hosted remotely** and use the verified v2 URL below.

1. On **New remote MCP server**, paste this value into **MCP server URL**:

   ```
   https://mcp.atlassian.com/v2/mcp
   ```

2. Click **Verify connectivity**.
3. Under **Identity**, keep **User Identity** selected.
4. Click **Save**.

On save, Speakeasy discovers Atlassian's Authorization Server and registers a client automatically. When that works, the server is ready. When it cannot, the server is kept **Disabled** and the result says to finish setup in **Settings > Sign-in > Credentials**.

<!-- screenshot: New remote MCP server after Verify connectivity, with the v2 Atlassian URL and User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings > Sign-in > Credentials**. Check the credential list first. If it already includes an **Each person's own account** credential, keep it. Otherwise:

1. Click **Add credential**.
2. Select **Each person's own account**.
3. Keep the Atlassian sign-in settings Speakeasy discovers from the remote server. There is no **Client ID** or secret to paste.
4. Click **Add credential**.

If the server is **Disabled**, open **Settings > General > Availability**, select **Enabled**, click **Save**, and then click **Continue**.

If Speakeasy does not discover an Authorization Server, confirm the remote URL matches this value before retrying setup:

```text
https://mcp.atlassian.com/v2/mcp
```

If the picker shows multiple Authorization Servers, use the one whose issuer matches `authorization_servers` in [Atlassian's OAuth discovery metadata](https://mcp.atlassian.com/.well-known/oauth-protected-resource/v2/mcp). A matching hostname alone is not enough.

When a person first uses the server, Atlassian prompts them in the browser:

1. Sign in with the intended Atlassian account.
2. Authorize the intended Atlassian Cloud site.
3. Enable the intended Atlassian apps.

If organization policy rejects the flow, complete [Allow the Speakeasy OAuth domain](external.md#allow-speakeasy-domain), then retry the connection.

<!-- screenshot: Settings > Sign-in > Credentials showing an existing Each person's own account credential, or Add a credential with Each person's own account selected -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Atlassian's MCP documentation](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/).
