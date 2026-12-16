# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Speakeasy guides you through installing the account-specific NetSuite MCP Standard Tools server, connecting the public OAuth client, signing in, and testing the connection.

In the MCP Catalog, find **NetSuite** and select **Add**. Select **User Identity**, then select **Add to Project**. If your project uses Guardrails, select **Continue** through that step. In the wizard, enter the domain-form account ID recorded in [Record the account ID and MCP URL](external.md#record-account-mcp-url), such as `123456` or `123456-sb1`. The wizard combines it with the fixed `/services/mcp/v1/suiteapp/com.netsuite.mcpstandardtools` path. When **Create OAuth integration** appears, reuse the **Client ID** from [Create the OAuth integration](external.md#create-oauth-integration). This public client has no client secret to enter. Finish setup.

The NetSuite integration must remain a public client that uses Authorization Code Grant with PKCE. Its redirect URI must exactly match `{{ gram.oauth.callback_url }}`, and `mcp` must be its only OAuth scope.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **Hosted remotely**.
4. On **New remote MCP server**, paste the account-specific endpoint you formed in [Record the account-specific MCP URL](external.md#record-account-mcp-url) into **MCP server URL**.
5. Leave **User session issuer** at its default.
6. Click **Verify connectivity**.
7. Under **Identity**, select **User Identity** if it is not already selected.
8. If **Guardrails** appears, leave it off.
9. Click **Save**.

If Speakeasy keeps the new server **Disabled** and says to finish setup in **Settings > Sign-in > Credentials**, that is expected; the next section finishes it.

<!-- screenshot: New remote MCP server after Verify connectivity, with the NetSuite endpoint (account ID redacted) and User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Guided setup saves the account-specific endpoint and OAuth client for you. If it completed successfully, do not add the same server or credential again.

For manual setup or recovery, add a credential that uses the NetSuite Authorization Server and the integration's public client. In each value below, replace `<accountid>` with the domain-form account ID from the SuiteTalk URL you copied in [Record the account ID and MCP URL](external.md#record-account-mcp-url).

1. Open the server's **Settings > Sign-in > Credentials**.
2. Keep an enabled credential that matches this NetSuite account and Client ID. If a matching credential is disabled, select **Turn on**. If there is no match, select **Add credential**.
3. Choose **Each person's own account**, enter a recognizable **Name**, then choose **New from scratch** under **Sign-in**.
4. Under **Authorization server**, look for the server whose issuer is `https://<accountid>.suitetalk.api.netsuite.com`. If it is listed, select it and continue with step 9. If it is not listed, select **Authorization Servers**, then select **New Authorization Server**.
5. Choose this server's project under **Scope**. In **Issuer URL**, enter:

   ```text
   https://<accountid>.suitetalk.api.netsuite.com
   ```

6. Keep the derived **Slug** and **Display name**. In **Authorization Endpoint**, enter:

   ```text
   https://<accountid>.app.netsuite.com/app/login/oauth2/authorize.nl
   ```

7. In **Token endpoint**, enter:

   ```text
   https://<accountid>.suitetalk.api.netsuite.com/services/rest/auth/oauth2/v1/token
   ```

8. Leave **Registration Endpoint (optional)** and **JWKS URI (optional)** empty and select **Create**. Return to the server's **Settings > Sign-in > Credentials**, select **Add credential**, repeat step 3, and select the new Authorization Server.
9. Set **Client type** to **Manual** and paste the **Client ID** from [Create the OAuth integration](external.md#create-oauth-integration). This public client has no client secret, so leave **Client Secret (optional)** empty and set **Token endpoint auth method** to `none`.
10. Under **Scopes**, enter only `mcp`. NetSuite accepts `mcp` only on its own.
11. Confirm that the displayed **Redirect URI** matches the callback you registered in [Create the OAuth integration](external.md#create-oauth-integration), then select **Add credential**.
12. If the server is still disabled, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted.

When a person first uses the server, NetSuite's browser sign-in appears. Sign in with the scoped non-Administrator role assigned in [Configure a scoped non-admin role](external.md#configure-scoped-role), review the allow/deny prompt, and allow access only after reviewing your organization's data-sharing controls.

<!-- screenshot: Settings > Sign-in > Credentials while adding a per-person NetSuite credential with the account-specific Authorization Server and Manual client selected; values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [NetSuite's MCP documentation](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/article_4160616848.html).
