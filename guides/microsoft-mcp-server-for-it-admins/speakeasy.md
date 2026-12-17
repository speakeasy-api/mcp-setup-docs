# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open the **Add MCP server** page.
3. Choose **Hosted remotely**.
4. On **New remote MCP server**, paste this URL into **MCP server URL**:

   ```text
   https://mcp.svc.cloud.microsoft/admin
   ```

5. Select **Verify connectivity** if prompted.
6. Under **Identity**, select **User identity**.
7. Select **Save**.

The server's **Overview** normally opens. If identity setup is incomplete, the server remains disabled and **Settings** opens instead.

<!-- screenshot: New remote MCP server after Verify connectivity, with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings**, select **Sign-in**, and find **Credentials**. Keep an enabled credential that uses the Microsoft organizational authorization server and the client application you registered. Select **Turn on** for a disabled matching credential. If no matching credential exists:

1. Select **Add credential**.
2. Choose **Each person's own account**.
3. Choose **New from scratch**.
4. Confirm the authorization server is `https://login.microsoftonline.com/organizations/v2.0`. If discovery asks for explicit endpoints, use `https://login.microsoftonline.com/organizations/oauth2/v2.0/authorize` for authorization and `https://login.microsoftonline.com/organizations/oauth2/v2.0/token` for tokens.
5. Enter the [Application (client) ID](external.md#register-client-application).
6. Leave the client secret empty. This is a public client application.
7. Leave **Scopes** blank. Speakeasy requests the scopes from Microsoft. Manage [Microsoft Graph permissions](external.md#add-graph-permissions) in Entra.
8. Confirm the displayed **Redirect URI** matches `{{ gram.oauth.callback_url }}`, then add the credential.
9. Under **Settings > General > Availability**, if the server is **Disabled**, choose **Enabled**, select **Save**, then select **Continue** if prompted.

When a person first uses the server, they sign in with their own Microsoft work account and complete Microsoft's authorization prompts. The app registration's Microsoft Graph permissions and the person's tenant role determine which operations succeed.

To check the recommended read-only setup, ask “Who has the Global Administrator role in Entra?” and “Which Intune devices haven't synced in 30 days?”

Entra changes require a client that supports elicitation on MCP protocol version `2026-07-28` so the person can confirm each change. Intune access is read-only.

<!-- screenshot: Settings > Sign-in > Credentials with the Microsoft organizational authorization server and public client; values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Microsoft's MCP documentation](https://learn.microsoft.com/en-us/graph/mcp-server/get-started).
