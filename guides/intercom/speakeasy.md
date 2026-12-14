# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **Hosted remotely**. Use this path because the server URL depends on the Intercom workspace's region.
4. On **New remote MCP server**, paste the remote URL from [Identify the workspace region](external.md#identify-workspace-region) into **MCP server URL**.
5. Select **Verify connectivity** if prompted.
6. Under **Identity**, select **User identity**.
7. Select **Save**.

On save, Speakeasy discovers Intercom's Authorization Server and registers a Client automatically through Dynamic Client Registration. There is no Client ID or secret to paste. When registration cannot finish, Speakeasy keeps the server **Disabled** and asks you to complete its credentials in the server settings. Continue to [Connect your credentials](#connect-speakeasy-credentials).

<!-- screenshot: New remote MCP server after Verify connectivity, with the Intercom remote URL entered and User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Check for an enabled Intercom credential that matches this server. If one exists, keep it and continue to step 7.
3. If a matching credential exists but is off, use its **Turn on** switch rather than creating another credential, then continue to step 7.
4. If no matching credential exists, select **Add credential**, then choose **Each person's own account**.
5. Keep the Intercom sign-in detected from this server. Confirm that its issuer matches the workspace region:
   - US: `https://mcp.intercom.com`
   - EU: `https://mcp.eu.intercom.com`
6. Choose **New from scratch**, then choose **Dynamic Client Registration (DCR)** so Speakeasy can register the Client automatically. Select **Add credential**.
7. If the server is disabled, go to **Settings > General > Availability**, select **Enabled**, and select **Save**. If prompted to confirm the change, select **Continue**.

If Intercom rejects the callback, confirm that Intercom has completed [Allow the Speakeasy callback](external.md#allow-speakeasy-callback) for the exact callback URL, then try adding the credential again.

The first time each person uses the server, Intercom opens a browser authorization flow:

1. On the Intercom MCP consent page, confirm that **Redirects to** shows the expected Speakeasy address. If the address is unexpected or the person did not start the connection, select **Cancel**.
2. Select **Allow**.
3. On Intercom's authorization screen, sign in to the intended workspace and authorize access.

If Intercom reports technical difficulties after approval, remove the connection and check that the server uses the endpoint for the workspace's region. If **Allow** reports that authorization could not be completed, start the connection again and complete only one browser flow within 15 minutes.

<!-- screenshot: Sign-in > Credentials with an Intercom DCR credential enabled; values redacted -->

This guide covers setup only. For billing, tool behavior, limits, and anything beyond setup, see [Intercom's MCP documentation](https://developers.intercom.com/docs/guides/mcp).
