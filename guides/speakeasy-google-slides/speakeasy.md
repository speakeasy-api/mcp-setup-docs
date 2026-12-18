# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Google Slides` and open the Google Slides entry.
5. Confirm the entry uses this endpoint:

   ```
   https://catalog.speakeasy.com/slides/mcp
   ```

6. Select **Add**.
7. If **Select endpoints to include** appears, leave `https://catalog.speakeasy.com/slides/mcp` checked and select **Continue**.
8. If **Identity** is offered, select **User identity**.
9. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on **Guardrails**.
10. If **Finish setup** appears, select it to open the server's settings. Otherwise, after **Added to your project**, select **View server**.

If automatic identity setup cannot finish, the server remains disabled until you configure its Google credential in the next section.

<!-- screenshot: Google Slides catalogue entry with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open **Settings > Sign-in > Credentials**. Keep an enabled credential that matches this server and `https://accounts.google.com`. If a matching credential is disabled, select **Turn on**. Otherwise, select **Add credential** and configure it:

1. Enter a recognizable **Name**.
2. Choose **Each person's own account**.
3. Under **Sign-in**, keep **New from scratch**.
4. Confirm the **Authorization Server** is `https://accounts.google.com`.
5. If **Client type** appears, keep **Manual**.
6. Paste the **Client ID** from [Copy the OAuth credentials](external.md#copy-oauth-credentials) into **Client ID**.
7. Paste the **Client secret** from the same section into **Client secret**.
8. Under **Scopes**, enter this value on one line:

   ```
   https://www.googleapis.com/auth/presentations.readonly https://www.googleapis.com/auth/presentations
   ```

9. Select **Add credential**.

If the server is still disabled after the credential is configured:

1. Open **Settings > General > Availability**.
2. Choose **Enabled**.
3. Select **Save**.
4. Select **Continue** if prompted.

At first connection, each person completes Google's browser authorization with an account in your Google Workspace organization that can access the intended presentations.

<!-- screenshot: Sign-in > Credentials showing the Google credential with values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Google's Slides API documentation](https://developers.google.com/workspace/slides/api/guides/overview).
