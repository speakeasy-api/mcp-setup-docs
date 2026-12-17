# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **Hosted remotely**.
4. On **New remote MCP server**, paste this URL into **MCP server URL**:

   ```
   https://slidesmcp.googleapis.com/mcp/v1
   ```

5. Leave **User session issuer** at its default.
6. Click **Verify connectivity**.
7. After verification succeeds, select **User Identity** under **Identity**. The page preselects **No Identity** for this server, so change it.
8. Click **Save**.

Speakeasy keeps the new server **Disabled** until its credential is configured. Continue in **Settings > Sign-in > Credentials**.

<!-- screenshot: New remote MCP server after Verify connectivity, with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open **Settings > Sign-in > Credentials**. Keep an enabled credential that matches this server and the Google Authorization Server. If a matching credential is disabled, click **Turn on**. Otherwise, click **Add credential** and configure it:

1. Enter a recognizable **Name**.
2. Choose **Each person's own account**.
3. Under **Sign-in**, keep **New from scratch**.
4. Confirm the **Authorization Server** is `https://accounts.google.com`.
5. If **Client type** is shown, keep **Manual**. Google does not support dynamic client registration for this server.
6. Paste the **Client ID** from [Copy the OAuth credentials](external.md#copy-oauth-credentials) into **Client ID**.
7. Paste the **Client secret** from [Copy the OAuth credentials](external.md#copy-oauth-credentials) into **Client secret**. Google requires this secret even if the field is described as optional.
8. Under **Scopes**, enter this value on one line:

   ```
   https://www.googleapis.com/auth/drive.readonly https://www.googleapis.com/auth/drive.file https://www.googleapis.com/auth/presentations.readonly https://www.googleapis.com/auth/presentations
   ```

   Do not leave **Scopes** blank. A blank value also requests full Google Drive access (`https://www.googleapis.com/auth/drive`), which the consent screen does not grant.

9. Click **Add credential**.

If the server is still disabled:

1. Open **Settings > General > Availability**.
2. Select **Enabled**.
3. Click **Save**.
4. Confirm the availability change.

At first connection, complete Google's browser authorization with an account that can access the intended presentations. An **External** app in **Testing** also requires that account under **Test users**.

<!-- screenshot: Settings > Sign-in > Credentials with Each person's own account, the Google Authorization Server, Manual, and credential values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Google's Slides MCP documentation](https://developers.google.com/workspace/slides/api/guides/configure-mcp-server).
