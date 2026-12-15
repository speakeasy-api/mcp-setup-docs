# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Take the guesswork out of connecting Slack to your agents. Speakeasy guides you through the required configuration and helps you verify the connection, so you can get started with confidence.

In the MCP Catalog, find **Slack** and click **Add**. Select **User Identity** to start guided setup.

## Manual setup in Speakeasy {#connect-in-the-control-plane}

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the sidebar, under **MCP Gateway**, select **MCP** and click **Add new**.
2. Choose **From the catalog**.
3. On the **MCP Catalog** page, search for **Slack**, open the entry, and click **Add**.
4. In the **Add to Project** dialog, keep **User Identity** selected. Click
   **Add to Project** when shown. If the button says **Continue**, click it, then
   click **Skip for now** on the **Guardrails** step.

The server stays **Disabled** until you finish identity setup. Click
**Finish setup** to open its settings and configure the app credentials.

<!-- screenshot: Slack's catalog entry with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. [Create or configure the Slack app](external.md#create-app-from-manifest).
   The prefilled creation link already sets MCP access, all 30 user scopes,
   and the callback. Do not repeat those settings in Slack.
2. Under **Identity**, select **User Identity**. In **Choose an identity
   provider**, confirm Slack's issuer is selected:

   ```text
   https://mcp.slack.com
   ```

   It is badged **Will be created** if the project has no Slack provider yet.
3. Choose **Manual**. Paste the [Client ID and Client Secret](external.md#copy-client-credentials).
   Slack requires the secret even if the field says **Optional**.
4. Open **Advanced** and open the **Scope** dropdown. Select the exact user
   scopes configured on the Slack app. For the full prefilled manifest, select
   all 30 scopes in the list.

   If you removed permissions in Slack, leave the same scopes unselected here.
   Do not leave **Scope** blank or select permissions that the app does not grant.

   <!-- screenshot: Settings > Identity with User Identity, Slack provider, Manual credentials, and full scopes; values redacted -->

   ![Identity settings with User Identity, the Slack provider, Manual client credentials, and all 30 scopes selected; values redacted](https://raw.githubusercontent.com/speakeasy-api/mcp-setup-docs/main/guides/slack/assets/speakeasy-identity-settings.png)

5. Click **Save** and confirm with **Save changes** if asked.
6. In **Settings > Danger Zone > Server Availability**, turn on
   **Enable MCP server**.

   ![Server Availability toggle in the Danger Zone, set to Enabled](https://raw.githubusercontent.com/speakeasy-api/mcp-setup-docs/main/guides/slack/assets/speakeasy-server-availability.png)

When a person first uses the server, Slack asks them to authorize access with
their own account. Saving client credentials does not grant anyone access to
Slack data. If you change scopes after creating the app, update them in both
Slack and Speakeasy, then complete any required approval or authorization.

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Slack's MCP documentation](https://docs.slack.dev/ai/slack-mcp-server/).
