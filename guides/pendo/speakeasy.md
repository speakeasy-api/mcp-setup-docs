# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **Hosted remotely**.
4. On **New remote MCP server**, paste the [Pendo endpoint for your subscription's region](external.md#choose-pendo-region) into **MCP server URL**.
5. Select **Verify connectivity** if prompted.
6. Under **Identity**, select **User identity**.
7. Select **Save**.

The server's **Overview** normally opens. If identity setup is incomplete, the server stays disabled and **Settings** opens instead. Speakeasy discovers the endpoint's regional Pendo authorization server and uses a Client ID Metadata Document (CIMD); there is no client ID or secret to enter.

<!-- screenshot: New remote MCP server with the matching regional Pendo endpoint and User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

The add flow normally discovers Pendo and creates a CIMD credential automatically. If the server is enabled and its matching credential is configured, continue to verification.

For recovery, open **Settings > Sign-in > Credentials** and find a Pendo credential whose authorization-server issuer matches the hostname in the selected MCP endpoint. Keep a matching enabled credential. If it is disabled, select **Turn on**. If no matching credential exists:

1. Select **Add credential**.
2. Choose **Each person's own account**.
3. Choose **New from scratch**.
4. In **Authorization Server**, choose the issuer whose hostname exactly matches the selected Pendo endpoint.
5. Choose **Client ID Metadata Document (CIMD)**.
6. Select **Add credential**.

No API key, client ID, client secret, callback URL, or manually entered scope is required. If the server is disabled after its credential is configured, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, Pendo opens in their browser. Sign in with an account in the subscription for this endpoint and approve access.

<!-- screenshot: Sign-in > Credentials showing the enabled CIMD credential and matching regional Pendo issuer, with account information redacted -->

### Verify the connection {#verify-connection}

1. Open the Pendo server's **Inspect** tab.
2. If **Sign in to see this server's tools** appears, select **Connect account** and complete the Pendo sign-in.
3. Confirm that the **Tools** list appears.

Loading the list sends `tools/list` and does not invoke any Pendo tool, so it cannot create, update, or delete Pendo data. Do not run a tool for this setup check.

<!-- screenshot: Inspect showing the Pendo Tools list, with account and subscription information redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Pendo's MCP documentation](https://support.pendo.io/hc/en-us/articles/51020341547419-Overview-of-the-Pendo-MCP-server).
