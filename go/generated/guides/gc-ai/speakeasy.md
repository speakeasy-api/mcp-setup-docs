# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Speakeasy guides you through the GC AI prerequisite, automatic OAuth registration, sign-in, and connection test.

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new**, choose **From the catalog**, find **GC AI**, and select **Add**.
3. Under **Identity**, keep **User Identity** selected, then select **Add to Project**. If a **Guardrails** step appears, complete it or select **Skip**.
4. If the GC AI-specific **Setup** wizard does not open automatically, open the server and select **Setup**.
5. On **Enable MCP**, follow [Enable MCP in GC AI](external.md#enable-mcp-in-gc-ai), then select **Continue**.
6. Under **GC AI sign-in**, select **Sign in**. Complete the GC AI sign-in and authorization prompts in your browser.
7. Under **Connection test**, select **Test connection**.

The connection test is read-only: Speakeasy loads the server's tool list and reports the tool count without invoking a GC AI tool. To verify account access afterward, ask the connected assistant to **List my GC AI projects**. GC AI documents this as a read-only check using `get_projects`.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

Complete [Enable MCP in GC AI](external.md#enable-mcp-in-gc-ai) first.

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `GC AI` in **Search MCP servers...**.
5. Open the **GC AI** entry for `https://app.gc.ai/api/mcp` and select **Add**.
6. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
7. Select **Add to Project**. If the button reads **Continue**, select it, then complete the **Guardrails** step or select **Skip**.
8. If the GC AI-specific **Setup** wizard opens automatically, resume at **Enable MCP** in step 5 of [Guided setup](#guided-setup). If **Added to your project** appears instead, select **View server**.

Speakeasy discovers GC AI's authorization server at `https://app.gc.ai/` and registers a confidential OAuth client dynamically. Keep the trailing slash in the authorization server URL. There is no **Client ID**, client secret, or scope to enter.

<!-- screenshot: GC AI catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings**, select **Sign-in**, and find **Credentials**. If a matching GC AI credential already appears and is enabled, leave it in place. If a matching credential is off, use its **Turn on** switch before creating another credential.

If no matching credential appears:

1. Select **Add credential**.
2. Choose **Each person's own account**.
3. Enter a recognizable **Name**.
4. Keep **New from scratch**, confirm the authorization server is `https://app.gc.ai/`, then choose **Dynamic Client Registration (DCR)**.
5. Select **Add credential**.

If the server shows **Disabled**, open **Settings > General > Availability**, select **Enabled**, and select **Save**. Select **Continue** if a confirmation appears.

Each person signs in with their own GC AI account the first time they use the server. To run a read-only verification, ask the connected assistant to **List my GC AI projects**. This calls GC AI's read-only `get_projects` tool and confirms the connection is scoped to that account.

<!-- screenshot: Settings > Sign-in > Credentials showing the enabled GC AI DCR credential and authorization server https://app.gc.ai/; no credential values shown -->

This guide covers setup only. For supported tools, behavior, and beta status, see [GC AI's MCP documentation](https://docs.gc.ai/api-reference/mcp/connecting).
