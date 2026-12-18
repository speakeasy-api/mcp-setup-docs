# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Take the guesswork out of connecting Salesforce to your agents. Speakeasy guides
you through choosing the endpoint, registering the agent in Salesforce, saving
its OAuth credentials, signing in, and testing the connection.

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select
   **MCP**, then click **Add new**.
2. Choose **From the catalog**.
3. On **MCP Catalog**, search for `Salesforce`, open the entry, and select
   **Add**.
4. Under **Select endpoints to include**, select only the URL recorded in
   [Choose and enable an MCP server](external.md#enable-sobject-server). Clear
   every other endpoint, then select **Continue**.
5. Under **Identity**, select **User identity**.
6. Select **Add to Project**. If the button says **Continue**, select it, then
   select **Skip** on **Guardrails** to proceed without adding a guardrail.
7. **Setup** opens automatically. Follow the Salesforce steps there to register
   the agent, enter its Consumer Key and Consumer Secret, sign in, and test the
   connection.

<!-- screenshot: Salesforce catalog endpoint selector with only the approved production or sandbox URL selected -->

### Add the server in Speakeasy {#add-server-in-speakeasy}

The guided setup above is the supported catalog path. If you completed the
Salesforce steps before opening Speakeasy, use the same path and confirm the
selected endpoint, org type, agent registration, and credentials when **Setup**
opens. Do not select more than one endpoint.

### Connect your credentials {#connect-speakeasy-credentials}

Guided setup saves the registered agent's Consumer Key and Consumer Secret. If
that credential is missing or disabled:

1. Open the server's **Settings > Sign-in > Credentials**.
2. Keep the matching enabled credential. If the match is disabled, select
   **Turn on**. Select **Add credential** only when a new credential is needed.
3. Choose **Each person's own account**.
4. Choose **New from scratch**.
5. Confirm the authorization server is `https://login.salesforce.com` for a
   production endpoint or `https://test.salesforce.com` for a sandbox endpoint.
   If the org blocks the standard login host, use the target org's My Domain.
6. Paste the [**Consumer Key**](external.md#copy-agent-credentials) into
   **Client ID**.
7. Paste the [**Consumer Secret**](external.md#copy-agent-credentials) into
   **Client secret**.
8. Confirm the callback shown by Speakeasy matches the **Redirect URL** entered
   during [agent registration](external.md#register-agent).
9. Enter `mcp_api refresh_token` as the OAuth scopes, then finish adding the
   credential.

If setup is complete but the server remains disabled, open **Settings > General
> Availability**, choose **Enabled**, select **Save**, then select **Continue**
if prompted.

Before the first authorization, sign out of other Salesforce orgs in your
default browser, sign in only to the target org, and leave that session open.
Each person signs in when first prompted, and their Salesforce permissions
govern the session.

<!-- screenshot: Sign-in > Credentials showing the configured Salesforce credential, with both values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior,
limits — see [Salesforce's MCP documentation](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html).
