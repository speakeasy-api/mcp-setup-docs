# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **Hosted remotely**.
4. On **New remote MCP server**, paste the endpoint you recorded in [Identify the Datadog site](external.md#identify-datadog-site) into **MCP server URL**.
5. Select **Verify connectivity** if prompted.
6. Under **Identity**, select **User identity**.
7. Select **Save**. The server's **Overview** normally opens. If identity setup is incomplete, the server stays disabled and **Settings** opens instead.

Speakeasy discovers your region's Datadog OAuth issuer and uses dynamic client registration automatically. There is no **Client ID** or secret to paste.

<!-- screenshot: New remote MCP server after Verify connectivity, with a Datadog endpoint entered and User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Setup normally creates and enables the matching credential automatically. If the server remains disabled or needs credential recovery:

1. Open **Settings > Sign-in > Credentials**.
2. If the credential setup just created for this server is disabled, select **Turn on**.
3. If no credential was created, or you cannot verify its region, select **Add credential**, choose **Each person's own account**, then choose **New from scratch**.
4. Under **Authorization Server**, keep the detected selection if its displayed issuer URL exactly matches the endpoint you recorded in [Identify the Datadog site](external.md#identify-datadog-site). Otherwise open the picker and choose the exact match; its rows show each authorization server's name and issuer URL. Do not choose another Datadog region.
5. Datadog advertises dynamic client registration, so there is no client ID or secret to enter and no scope to add. Select **Add credential** at the bottom of the form to create the credential and add a newly detected authorization server.
6. If the server is disabled after the credential is ready, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, they sign in to Datadog, select the organization, and authorize access. Each person can reach only what their Datadog roles allow.

<!-- screenshot: Sign-in > Credentials showing the configured Datadog credential, values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Datadog's MCP documentation](https://docs.datadoghq.com/mcp_server/).
