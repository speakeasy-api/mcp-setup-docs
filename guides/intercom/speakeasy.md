# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **Hosted remotely**.
4. On **New remote MCP server**, paste the remote URL from [Identify the workspace region](external.md#identify-workspace-region) into **MCP server URL**.
5. Leave **MCP Sign-in** at its default.
6. Click **Verify connectivity**.
7. Under **Identity**, select **User identity**. The page preselects **No identity** for this server, so change it.
8. Click **Save**.

Speakeasy keeps the new server **Disabled** and says to finish setup in the server settings. This is expected for Intercom; the next section finishes it.

<!-- screenshot: New remote MCP server after Verify connectivity, with the Intercom remote URL entered and User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Create a credential that uses the manually registered Intercom app. Use the values for the region you recorded in [Identify the workspace region](external.md#identify-workspace-region).

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Select **Add credential**, then choose **Each person's own account**.
3. Under **Sign-in (required)**, choose **New from scratch**.
4. Under **Authorization Server**, check for a server configured with the values below. If one exists, select it and continue to step 10. Otherwise, open **Authorization Servers** in a new browser tab.
5. Select **New Authorization Server**. Keep **Scope** set to the current project unless the organization intends to share this Intercom app across projects.
6. In **Issuer URL**, enter the value for the workspace region:

   US workspace:

   ```text
   https://mcp.intercom.com
   ```

   EU workspace:

   ```text
   https://mcp.eu.intercom.com
   ```

   Give it a display name that identifies the manual Intercom app and region.

7. Under **Endpoints**, enter the **Authorization Endpoint** for the workspace region:

   US workspace:

   ```text
   https://app.intercom.com/oauth
   ```

   EU workspace:

   ```text
   https://app.eu.intercom.com/oauth
   ```

   Do not select **Discover**: it fills in Intercom's MCP `/authorize` and `/token` endpoints, which do not work with the Developer Hub app.

8. In **Token Endpoint**, enter this value for either region, then select **Create**:

   ```text
   https://api.intercom.io/auth/eagle/token
   ```

9. Return to the credential sheet, repeat steps 2 and 3 if needed, then select the Authorization Server you created.
10. Under **Client type**, select **Manual**.
11. Paste the **Client ID** from [Copy the client credentials](external.md#copy-client-credentials) into **Client ID**.
12. Paste the **Client secret** from [Copy the client credentials](external.md#copy-client-credentials) into **Client secret**. Intercom requires the secret.
13. Leave **Scopes** empty. The permissions you selected in [Configure OAuth](external.md#configure-oauth) apply.
14. Select **Add credential**.
15. If the server is disabled, go to **Settings > General > Availability**, select **Enabled**, and select **Save**. If prompted to confirm the change, select **Continue**.

When a person first uses the server, Intercom's browser authorization prompt appears. Complete it with an account in the intended workspace.

<!-- screenshot: Settings > Sign-in > Credentials with the manual Intercom credential and Authorization Server selected; values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Intercom's MCP documentation](https://developers.intercom.com/docs/guides/mcp).
