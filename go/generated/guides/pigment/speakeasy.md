# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Use Pigment's guided setup to enter the generated workspace endpoint, allow the Speakeasy callback, finish Dynamic Client Registration, sign in, and verify the default read-only connection.

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**. Select **Add new**, choose **From the catalog**, find **Pigment** in the **MCP Catalog**, and select **Add**. Keep **User identity** selected. Select **Add to Project**; if the button reads **Continue**, select it, then select **Skip** on the **Guardrails** step. In the Pigment-specific **Setup** wizard:

1. Review the prerequisites. Pigment AI must be active, and a Pigment Security Administrator, Workspace Administrator, or Primary Owner must complete the workspace steps.
2. Paste the generated **MCP endpoint URL** from [Enable MCP and copy the workspace endpoint](external.md#enable-mcp-and-copy-endpoint).
3. Copy the entire callback shown by the wizard. Open the Pigment setup instructions and complete [Register the Speakeasy callback](external.md#register-speakeasy-callback).
4. Return to the wizard, select **Callback URL added**, and continue. Speakeasy discovers Pigment's authorization server and completes Dynamic Client Registration. There is no client ID or client secret to paste.
5. Select **Sign in** and authorize the connection with the intended Pigment account.
6. Select **Test connection**. Verify the connection in Pigment's default, or public, read-only mode. Advanced mode is not required.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. Complete [Review MCP access](external.md#review-mcp-access), [Enable MCP and copy the workspace endpoint](external.md#enable-mcp-and-copy-endpoint), and [Register the Speakeasy callback](external.md#register-speakeasy-callback).
2. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
3. Select **Add new** to open **Add MCP server**.
4. Choose **From the catalog**.
5. On **MCP Catalog**, enter `Pigment` in **Search MCP servers...**.
6. Open the **Pigment** entry and select **Add**.
7. In **Add to Project**, keep **User identity** selected.
8. Select **Add to Project**. If the button reads **Continue**, select it, then select **Skip** on the **Guardrails** step.
9. When the Pigment-specific **Setup** wizard opens, paste the generated endpoint for this workspace. Continue with [Guided setup](#guided-setup). If the generic completion dialog appears instead, select **View server**, then continue with [Connect your credentials](#connect-speakeasy-credentials).

The generated endpoint belongs to one Pigment workspace. Do not substitute a workspace ID or reuse another workspace's URL. Speakeasy uses the endpoint to discover Pigment's authorization server and register a client dynamically; there is no client ID or secret to enter.

<!-- screenshot: Pigment's catalogue setup with User identity selected and the generated workspace endpoint field visible; obscure the endpoint and workspace details -->

### Connect your credentials {#connect-speakeasy-credentials}

Before connecting, confirm that the exact callback is registered under **Workspace Settings > Integrations > MCP** as described in [Register the Speakeasy callback](external.md#register-speakeasy-callback).

Open the server's **Settings > Sign-in > Credentials**. Check the credential list before adding anything. If an enabled per-user credential already matches this Pigment server, keep it.

1. If no enabled matching credential appears, select **Add credential**.
2. Choose **Each person's own account**.
3. Enter a recognizable **Name**.
4. Under **Sign-in**, choose **New from scratch**, then choose **Dynamic Client Registration (DCR)**. Keep the authorization server discovered from the generated Pigment endpoint.
5. Select **Add credential**. There is no client ID or client secret to paste.
6. If the server is **Disabled**, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted.
7. Return to **Setup**, select **Sign in**, and authorize with the intended Pigment account.
8. Select **Test connection**. Keep Pigment in its default/public read-only mode for this verification.

If Pigment rejects the callback, compare the callback shown in Speakeasy with the **Static URL** registered in Pigment. If authorization fails, confirm that MCP is still enabled and that the server uses the endpoint generated for the intended workspace. If the connection succeeds but expected applications or data are unavailable, review **Use AI Agents**, normal Pigment access rights, and **AI data access** in [Review MCP access](external.md#review-mcp-access).

<!-- screenshot: Settings > Sign-in > Credentials showing an enabled Pigment DCR credential; obscure the endpoint, user, and workspace details -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Pigment's MCP documentation](https://kb.pigment.com/docs/mcp-server-1).
