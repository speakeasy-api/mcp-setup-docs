# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

This path requires an **Asana** entry in the **MCP Catalog**. If it does not appear, stop and return after the catalogue entry is published.

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, find **Asana** using **Search MCP servers...**.
5. Open the **Asana** entry and click **Add**.
6. In **Add to Project**, keep **User Identity** under **Identity**.
7. If the primary button says **Add to Project**, click it. If it says **Continue**, click **Continue**, then click **Skip** on the guardrails step to add the server without a guardrail.

Asana needs a client registered by hand, so the server stays **Disabled**. Click **Finish setup** to open **Settings > Sign-in**.

<!-- screenshot: Asana's catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Under **Settings > Sign-in**, the **Add a credential** panel opens for the unfinished setup. If it is closed, click **Add credential** under **Credentials**.

1. Enter a recognizable **Name**.
2. Choose **Each person's own account**.
3. Under **Sign-in**, keep **New from scratch**.
4. Confirm the **Authorization Server** is this issuer:

   ```text
   https://app.asana.com
   ```

5. If **Client type** is shown, keep **Manual**. Asana requires a manually registered client.
6. Paste the **Client ID** from [Create the MCP app](external.md#create-mcp-app) into **Client ID**.
7. Paste the **Client secret** from [Create the MCP app](external.md#create-mcp-app) into **Client secret**. Asana requires it even if the field is described as optional.
8. Under **Scopes**, select `default`. Do not add other scopes; Asana rejects them with "Invalid scope(s) requested".
9. Click **Add credential**.

The registered redirect URI must match `{{ gram.oauth.callback_url }}` from [Configure the OAuth redirect](external.md#configure-oauth-redirect).

Then turn the server on:

1. Open **Settings > General > Availability**.
2. Select **Enabled**.
3. Click **Save**.
4. Confirm the availability change.

Each user sees Asana's authorization prompt the first time they use the server.

<!-- screenshot: Settings > Sign-in > Credentials with Each person's own account, the app.asana.com authorization server, Manual, and default selected; credential values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Asana's MCP documentation](https://developers.asana.com/docs/using-asanas-mcp-server).
