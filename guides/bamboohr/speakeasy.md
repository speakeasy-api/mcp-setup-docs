# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Speakeasy guides you through entering your BambooHR subdomain, registering the exact redirect URI, adding the OAuth application credentials, signing in, and testing the connection.

In the MCP Catalog, find **BambooHR** and select **Add**. Select **User Identity**, then select **Add to Project**. If your project uses Guardrails, select **Continue** through that step. In the wizard, open **Create OAuth app** and copy the exact **Redirect URI** it provides before creating or configuring the application in BambooHR. After BambooHR issues the **Client ID** and client secret, return to the wizard to enter them and finish setup.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

Because every BambooHR account has its own endpoint, use the hosted-remote path for manual setup:

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **Hosted remotely**.
4. Replace `<SUBDOMAIN>` with the part before `.bamboohr.com` in your BambooHR sign-in URL, then paste the result into **MCP server URL**:

   ```text
   https://<SUBDOMAIN>.bamboohr.com/api/mcp
   ```

5. Select **Verify connectivity** if prompted.
6. Under **Identity**, select **User identity**.
7. Select **Save**. The server's **Overview** normally opens. If identity setup is incomplete, the server stays disabled and **Settings** opens instead.

<!-- screenshot: New remote MCP server with the BambooHR tenant URL and User Identity selected; subdomain obscured -->

### Connect your credentials {#connect-speakeasy-credentials}

Guided setup saves the account-specific endpoint and OAuth application for you. If it completed successfully, do not add the same credential again.

For recovery, open **Settings > Sign-in > Credentials**. Keep an enabled credential that matches this server and `https://<SUBDOMAIN>.bamboohr.com`. If a matching credential is disabled, use **Turn on**.

If no matching credential exists:

1. Select **Add credential** and enter a recognizable **Name**.
2. Choose **Each person's own account**.
3. Under **Sign-in**, keep **New from scratch**.
4. Confirm the **Authorization Server** is `https://<SUBDOMAIN>.bamboohr.com`.
5. If **Client type** appears, choose **Manual**. BambooHR does not support dynamic client registration.
6. Paste the **Client ID** from [Register the OAuth application](external.md#register-oauth-application) into **Client ID**.
7. Paste the client secret from the same application into **Client secret**.
8. Configure `mcp`, `offline_access`, and only the entity scopes approved when the application was created.
9. Select **Add credential**.

The registered redirect URI must exactly match `{{ gram.oauth.callback_url }}`.

If the server remains disabled after setup, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted. Each person's BambooHR permissions determine the data and actions available to them, and each person signs in when first prompted.

Then follow [Authorize and check the connection](external.md#authorize-and-check) for each person who will use the server.

<!-- screenshot: Settings > Sign-in > Credentials showing the BambooHR authorization server and enabled credential; values redacted -->

This guide covers setup only. For tool behavior, permissions, and beta limitations, see [BambooHR's MCP Server documentation](https://documentation.bamboohr.com/docs/mcp-server).
