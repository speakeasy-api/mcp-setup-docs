# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **Hosted remotely**.
4. On **New remote MCP server**, paste this URL into **MCP server URL**:

   ```
   https://sheetsmcp.googleapis.com/mcp/v1
   ```

   This primary endpoint provides the full toolset, but Speakeasy cannot show
   Google's approval prompts. If users need to edit shared sheets that might
   require approval, enter Google's limited fallback instead:

   ```
   https://sheetsmcp.googleapis.com/mcp/v1self
   ```

   The fallback omits tools that always require approval. Any remaining action
   that requests approval still does not work through Speakeasy. See [Google's
   approval guidance](https://developers.google.com/workspace/guides/mcp-elicitation).

5. Select **Verify connectivity** if prompted.
6. Under **Identity**, select **User identity**. If the page preselects **No identity**, change it.
7. Select **Save**.

The server remains disabled while credential setup is incomplete. Continue in **Settings > Sign-in > Credentials**.

<!-- screenshot: New remote MCP server after Verify connectivity, with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open **Settings > Sign-in > Credentials**.
2. If a matching credential is enabled, skip to the availability steps below.
3. If a matching credential is disabled, select **Turn on**.
4. If the matching credential is now enabled, skip to the availability steps below.
5. If no matching credential exists, select **Add credential**.
6. Enter a recognizable **Name**.
7. Choose **Each person's own account**.
8. Under **Sign-in**, keep **New from scratch**.
9. Confirm the **Authorization Server** is `https://accounts.google.com`.
10. If **Client type** is shown, keep **Manual**. Google does not support dynamic client registration for this server.
11. Paste the **Client ID** from [Copy the OAuth credentials](external.md#copy-oauth-credentials) into **Client ID**.
12. Paste the **Client secret** from [Copy the OAuth credentials](external.md#copy-oauth-credentials) into **Client secret**. Google requires this secret even if the field is described as optional.
13. Under **Scopes**, enter this value on one line:

   ```
   https://www.googleapis.com/auth/drive.readonly https://www.googleapis.com/auth/drive.file https://www.googleapis.com/auth/spreadsheets.readonly https://www.googleapis.com/auth/spreadsheets
   ```

   Do not leave **Scopes** blank. A blank value also requests full Google Drive access (`https://www.googleapis.com/auth/drive`), which the consent screen does not grant.

14. Select **Add credential**.

If the server is still disabled:

1. Open **Settings > General > Availability**.
2. Choose **Enabled**.
3. Select **Save**.
4. Select **Continue** if prompted.

When a person first uses the server, Google's browser authorization prompt appears. They must sign in with an account that can access the intended Sheets and Drive files. If the app's audience is **External** and in **Testing**, the account must also be listed under **Test users**.

<!-- screenshot: Settings > Sign-in > Credentials with Each person's own account, the Google Authorization Server, Manual, and credential values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Google's Sheets MCP documentation](https://developers.google.com/workspace/sheets/api/guides/configure-mcp-server).
