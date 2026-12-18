# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Google Drive`.
5. Open the Speakeasy-hosted entry for `https://catalog.speakeasy.com/drive/mcp`, then select **Add**.
6. If **Select endpoints to include** appears, keep the hosted endpoint selected and click **Continue**.
7. Select **User identity** under **Identity** if it is offered, then select **Add to Project**.
8. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails** to proceed without adding a guardrail.

If **Setup** opens automatically, continue there. If the server was added but remains disabled pending identity setup, select **Finish setup** to open Settings. After **Added to your project**, select **View server**.

<!-- screenshot: the Google Drive catalog entry with the Speakeasy-hosted endpoint and User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open **Settings > Sign-in > Credentials**. Keep an enabled credential that matches this server and the Google Authorization Server. If a matching credential is disabled, click **Turn on**. Otherwise, click **Add credential** and configure it:

1. Enter a recognizable **Name**.
2. Choose **Each person's own account**.
3. Under **Sign-in**, keep **New from scratch**.
4. Confirm the **Authorization Server** is `https://accounts.google.com`.
5. Paste the client ID from [Create the OAuth client](external.md#create-oauth-client) into **Client ID**.
6. Paste the client secret from [Create the OAuth client](external.md#create-oauth-client) into **Client secret**.
7. Under **Scopes**, enter this value on one line:

   ```text
   https://www.googleapis.com/auth/drive.readonly
   ```

   This default enables only the server's search and read tools. Creating or copying files requires `https://www.googleapis.com/auth/drive.file`. Updating, sharing, or trashing arbitrary files requires the broader `https://www.googleapis.com/auth/drive` scope. Append an approved write scope here, separated by a space, only after adding the same scope under Google Auth platform **Data Access**. Speakeasy requests the scopes configured here every time, so signing in again by itself does not fix a missing write permission. Do not leave **Scopes** blank.

8. Click **Add credential**.

If the server is still disabled:

1. Open **Settings > General > Availability**.
2. Select **Enabled**.
3. Click **Save**.
4. Confirm the availability change.

At first connection, complete Google's browser authorization with an account that can access the intended files. An External app in Testing also requires that account under **Test users**.

If sign-in reports `redirect_uri_mismatch`, compare the redirect URI in Google Cloud with the value from [Create the OAuth client](external.md#create-oauth-client), including the scheme, host, path, and trailing slash. If Google denies the scope, confirm the account is an External test user when applicable and ask the Workspace administrator to review **Manage App Access**.

<!-- screenshot: Settings > Sign-in > Credentials with Each person's own account, Google Authorization Server, and credential values redacted -->

This guide covers setup only. For Drive authorization behavior and limits, see [Google's Drive API authorization guide](https://developers.google.com/workspace/drive/api/guides/api-specific-auth).
