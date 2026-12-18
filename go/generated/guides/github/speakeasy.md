# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Take the guesswork out of connecting GitHub to your agents. Speakeasy guides you through the required configuration and helps you verify the connection, so you can get started with confidence.

In the MCP Catalog, find **GitHub** and click **Add**. Select **User identity** to start guided setup.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, find GitHub using **Search MCP servers...**.
5. Open its entry and select **Add**.
6. If **Select endpoints to include** appears, obtain the approved toolset from the application or cloud security owner, keep those endpoints, and select **Continue**.
7. Under **Identity**, select **User identity**.
8. Select **Add to Project**. If the button says **Continue**, select it and then select **Skip** on **Guardrails**.

If the server stays disabled pending identity setup, select **Finish setup**
to open **Settings**. Otherwise, after **Added to your project**, select
**View server**.

<!-- screenshot: GitHub's catalog entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

For recovery, open **Settings > Sign-in > Credentials**. Look for a credential
that matches this GitHub server, the `https://github.com/login/oauth` issuer,
and manual client registration. Keep an enabled match. If a matching
credential is disabled, select **Turn on**. With a match enabled, skip the
numbered credential-creation steps and continue at the server-availability
check. Complete the numbered steps only if no match exists.

1. Select **Add credential**.
2. Choose **Each person's own account**.
3. Choose **New from scratch**.
4. Confirm the authorization server is `https://github.com/login/oauth`.
5. Enter the **Client ID** from [Generate the OAuth credentials](external.md#generate-oauth-credentials).
6. Enter the client secret from [Generate the OAuth credentials](external.md#generate-oauth-credentials). GitHub requires it.
7. Confirm the callback is `{{ gram.oauth.callback_url }}`.
8. Obtain the permitted scopes from the application or cloud security owner. Enter them on one line, starting from the full list GitHub's server advertises and deleting any the owner does not allow:

   ```text
   repo read:org read:user user:email read:packages write:packages read:project project gist notifications
   ```

   A blank scope requests every scope in this list, including `repo`,
   `write:packages`, and `gist`.

9. Select **Add credential**.

If the server is disabled, open **Settings > General > Availability**, choose
**Enabled**, select **Save**, then **Continue** if prompted. Each person signs
in to GitHub when first prompted.

#### Organization approval and SSO {#github-org-approval}

If the target organization restricts OAuth apps, have a user authorize the connection, then complete the following:

1. Have the user click their profile picture.
2. Have the user click **Settings**.
3. Under **Integrations**, have the user click **Applications**.
4. Have the user click **Authorized OAuth Apps**.
5. Have the user open this OAuth app.
6. Next to the target organization, have the user click **Request access**.
7. Have the user click **Request approval from owners**.

Then have an organization owner approve the pending request:

1. Click the profile picture.
2. Click **Organizations**.
3. Select the target organization.
4. Under the organization name, click **Settings**.
5. Under **Third-party Access**, click **OAuth app policy**.
6. Next to the app, click **Review**.
7. Click **Grant access**.

If the user's first authorization attempt was blocked before approval, have
the user retry it after access is granted.

<!-- screenshot: Settings > Sign-in > Credentials showing the GitHub credential, with credential values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior,
limits — see [GitHub's MCP documentation](https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md).
