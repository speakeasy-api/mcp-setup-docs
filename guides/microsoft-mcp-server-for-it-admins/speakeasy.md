# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open the **Add MCP server** page.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Microsoft MCP Server for IT Admins` in **Search MCP servers...**.
5. Open the **Microsoft MCP Server for IT Admins** entry and select **Add**.
6. Under **Identity**, select **User identity**.
7. Select **Add to Project**. If the button reads **Continue** instead, select it, then select **Skip** on the **Guardrails** step.
8. If **Setup** opens automatically, continue there. If the server is added but disabled, select **Finish setup** to open **Settings**. Otherwise, after **Added to your project** appears, select **View server**.

The server can remain disabled until its manually registered Microsoft client is configured.

<!-- screenshot: the Microsoft MCP Server for IT Admins catalog entry with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings**, select **Sign-in**, and find **Credentials**. Keep an enabled credential that uses the Microsoft organizational authorization server and the client application you registered. Select **Turn on** for a disabled matching credential. If no matching credential exists:

1. Select **Add credential**.
2. Choose **Each person's own account**.
3. Choose **New from scratch**.
4. Confirm the authorization server is `https://login.microsoftonline.com/organizations/v2.0`. If discovery asks for explicit endpoints, use `https://login.microsoftonline.com/organizations/oauth2/v2.0/authorize` for authorization and `https://login.microsoftonline.com/organizations/oauth2/v2.0/token` for tokens.
5. Enter the [Application (client) ID](external.md#register-client-application).
6. Leave the client secret empty. This is a public client application.
7. Enter these scopes, separated by spaces:

   ```text
   https://mcp.svc.cloud.microsoft/admin/MCP.Server.Access https://mcp.svc.cloud.microsoft/admin/User.Read
   ```

8. If a token endpoint authentication method is shown, select `client_secret_post`; Microsoft requires that setting in some clients even though the secret stays empty.
9. Confirm the displayed **Redirect URI** matches `{{ gram.oauth.callback_url }}`, then add the credential.
10. Under **Settings > General > Availability**, if the server is **Disabled**, choose **Enabled**, select **Save**, then select **Continue** if prompted.

When a person first uses the server, they sign in with their own Microsoft work account and complete Microsoft's authorization prompts. The app registration's Microsoft Graph permissions and the person's tenant role determine which operations succeed.

Write actions also require client support for MCP elicitation and Microsoft's latest supported protocol version. If a read succeeds but a write is denied, check client protocol support before changing permissions.

<!-- screenshot: Settings > Sign-in > Credentials with the Microsoft organizational authorization server and public client; values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Microsoft's MCP documentation](https://learn.microsoft.com/en-us/graph/mcp-server/get-started).
