# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, find **Zoom** using **Search MCP servers...**.
5. Open the **Zoom** entry and select **Add**.
6. In **Add to Project**, keep **User Identity** selected under **Identity**.
7. If the primary button says **Add to Project**, select it. If it says **Continue**, select **Continue**, then select **Skip** on the guardrails step.

Zoom requires a manually registered OAuth client, so the server stays **Disabled**. Select **Finish setup** to open **Settings > Sign-in**.

<!-- screenshot: Zoom's catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Under **Settings > Sign-in**, the **Add a credential** panel opens for the unfinished setup. If it is closed, select **Add credential** under **Credentials**.

1. Enter a recognizable **Name**.
2. Choose **Each person's own account**.
3. Under **Sign-in**, keep **New from scratch**.
4. Confirm the **Authorization Server** is `https://zoom.us`.
5. If **Client type** is shown, choose **Manual**.
6. Paste the [Client ID](external.md#copy-client-credentials) into **Client ID**.
7. Paste the [Client Secret](external.md#copy-client-credentials) into **Client secret**.
8. Under **Scopes**, select these nine scopes:
   - `meeting:read:search`
   - `meeting:read:assets`
   - `agentic_search:read:search`
   - `cloud_recording:read:list_user_recordings`
   - `cloud_recording:read:content`
   - `docs:write:import`
   - `docs:read:export`
   - `hub:write:content`
   - `hub:read:content`
9. Select **Add credential**.

The registered redirect URI in Zoom must exactly match `{{ gram.oauth.callback_url }}` from [Configure OAuth](external.md#configure-oauth).

Then turn the server on:

1. Open **Settings > General > Availability**.
2. Select **Enabled**.
3. Select **Save**.
4. Select **Continue** if prompted.

Each person signs in to Zoom and approves access the first time they use the server. If the Zoom account requires app pre-approval, an account administrator must approve the app first.

<!-- screenshot: Settings > Sign-in > Credentials with Each person's own account, zoom.us, Manual, and all nine scopes selected; credential values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Zoom's MCP documentation](https://developers.zoom.us/docs/mcp/zoom-mcp-server/).
