# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Speakeasy guides you through preparing Google Cloud access, configuring OAuth, connecting each user, and testing the Compute Engine connection.

In the MCP Catalog, find **Google Compute Engine** and click **Add**. Select **User Identity** to start guided setup.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**, then click **Add new** to open **Add MCP server**.

1. Choose **From the catalog**.
2. On the **MCP Catalog** page, search for `Google Compute Engine` in **Search MCP servers...**.
3. Open the **Google Compute Engine** catalog entry.
4. Click **Add**. This opens the **Add to Project** dialog.
5. Under **Identity**, select **User Identity**. The dialog preselects **No Identity** for this entry, so change it.
6. Click **Add to Project**.
7. If the dialog offers a **Guardrails** step, finish it or click **Skip for now**.

Finishing Add opens the server's **Setup** page. Follow the guided setup above, or continue with the manual fallback below. The server remains disabled until its credentials are configured.

<!-- screenshot: the Google Compute Engine catalog entry's Add to Project dialog with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

From the server's **Setup** page, open **Settings > Sign-in > Credentials**.

1. Confirm **User Identity** is selected.
2. Under **Choose an identity provider**, confirm the preselected Google provider (`https://accounts.google.com`). A new provider shows **Will be created**. If a different provider is preselected, open the picker, search in **Search identity providers…**, and choose the Google provider.
3. Choose **Manual**. If **Existing client** is preselected, switch to **Manual** unless that client is the one created in [Create the OAuth client](external.md#create-oauth-client) with the Compute Engine scope.
4. Paste the **Client ID** from [Copy the client credentials](external.md#copy-client-credentials) into **Client ID**.
5. Paste the **Client secret** from [Copy the client credentials](external.md#copy-client-credentials) into **Client secret**. Google requires this secret even though the field shows "Optional".
6. Under **Advanced > Scope**, enter this value. Do not leave **Scope** blank; without it, the token can lack Compute Engine access.

   ```
   https://www.googleapis.com/auth/compute
   ```

7. Click **Save**. If asked to confirm, click **Save changes**.

Turn the server on:

1. Open **Settings > General > Availability**.
2. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

Each user who then connects signs in with their own Google account. They need the roles from [Grant IAM roles](external.md#grant-iam-roles) and, while an **External** app's publishing status is **Testing**, a listing under **Test users** in [Configure the consent screen](external.md#consent-screen).

<!-- screenshot: Settings > Sign-in > Credentials with User Identity, the Google provider, and Manual selected; credentials redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Google's Compute Engine MCP documentation](https://docs.cloud.google.com/compute/docs/use-compute-engine-mcp).
