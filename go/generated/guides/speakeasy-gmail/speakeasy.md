# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Gmail`.
5. Open the **Gmail** entry described as **Speakeasy-hosted MCP server for searching, reading, and drafting Gmail messages.**
6. Select **Add**.
7. If **Select endpoints to include** appears, include only `https://catalog.speakeasy.com/gmail/mcp`, then select **Continue**.
8. Under **Identity**, select **User identity**.
9. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on **Guardrails**.
10. If **Setup** opens, continue there. If the server is added but disabled, select **Finish setup**. After **Added to your project**, select **View server**.

The catalogue entry has one endpoint. Do not substitute Google's separate Gmail MCP endpoint.

<!-- screenshot: the Gmail catalog entry showing the Speakeasy-hosted description and User identity -->

### Connect your credentials {#connect-speakeasy-credentials}

The OAuth client from [Create the OAuth client](external.md#create-oauth-client) lets each person connect their own Google account.

If setup did not already configure the credential, open the server's **Settings > Sign-in > Credentials**.

1. Select **Each person's own account**.
2. Select **Add credential**, then choose **New from scratch**.
3. Confirm that the authorization server is Google, with issuer `https://accounts.google.com`.
4. Choose manual client registration.
5. Enter the **Client ID** from [Create the OAuth client](external.md#create-oauth-client).
6. Enter the **Client Secret** from [Create the OAuth client](external.md#create-oauth-client).
7. Confirm that the displayed callback matches the URI registered in Google Auth Platform.
8. Leave **Scope** empty so the server requests the scopes needed by each tool. The five scopes approved in [Configure the OAuth consent screen](external.md#configure-oauth-consent) allow the full toolset; overriding this field with a reduced set can cause insufficient-scope errors.
9. Save or add the credential.
10. If the server is disabled, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted.

When each person first uses the server, Google's browser sign-in opens. They sign in with the Google account whose Gmail mailbox they intend to use and approve the requested access.

<!-- screenshot: Sign-in > Credentials showing the Google per-user credential, with client values redacted -->

This guide covers setup only. For anything beyond it — billing, Gmail API behavior, or limits — see the [Gmail API documentation](https://developers.google.com/workspace/gmail/api/reference/rest).
