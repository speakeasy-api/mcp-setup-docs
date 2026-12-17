# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Speakeasy guides you through adding HackerRank from the MCP Catalog, signing in with HackerRank for Work, and testing the connection. Complete [Request HackerRank MCP access](external.md#request-hackerrank-access) before starting.

1. In the MCP Catalog, find **HackerRank** and select **Add**.
2. Under **Identity**, keep **User Identity** selected, then select **Add to Project**. If a **Guardrails** step appears, complete it or select **Skip**.
3. If the HackerRank-specific **Setup** wizard does not open automatically, open the server and select **Setup**.
4. Under **HackerRank sign-in**, select **Sign in**. Complete the HackerRank for Work sign-in and authorization prompts in your browser.
5. Under **Connection test**, select **Test connection**.

The connection test is a read-only check: Speakeasy loads the server's tool list and reports the tool count without invoking a HackerRank tool.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

Complete [Request HackerRank MCP access](external.md#request-hackerrank-access) first.

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `HackerRank` in **Search MCP servers...**.
5. Open the **HackerRank** entry and select **Add**.
6. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
7. Select **Add to Project**. If the button reads **Continue**, select it, then complete the **Guardrails** step or select **Skip**.
8. If the HackerRank-specific **Setup** wizard opens automatically, continue with [Guided setup](#guided-setup). If **Added to your project** appears instead, select **View server**.

Speakeasy discovers HackerRank's authorization server and can register an OAuth client dynamically for the `mcp:hrw` scope. There is no **Client ID** or client secret to paste.

<!-- screenshot: HackerRank catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings**, select **Sign-in**, and find **Credentials**. If a matching HackerRank credential already appears and is enabled, leave it in place. If a matching credential is off, use its **Turn on** switch before creating another credential.

If no matching credential appears:

1. Select **Add credential**.
2. Choose **Each person's own account**.
3. Enter a recognizable **Name**.
4. Keep **New from scratch**, then choose **Dynamic Client Registration (DCR)** so Speakeasy can register the client automatically.
5. Select **Add credential**.

If the server shows **Disabled**, open **Settings > General > Availability**, select **Enabled**, and select **Save**. Select **Continue** if a confirmation appears.

Each person signs in with their own HackerRank for Work account the first time they use the server and completes HackerRank's authorization prompts. Before granting access, review the tools HackerRank exposes to that account and confirm they match your organization's intended permissions.

<!-- screenshot: Settings > Sign-in > Credentials showing the enabled HackerRank DCR credential; no credential values shown -->

This guide covers setup only. For supported resources and availability details, see [HackerRank's MCP documentation](https://support.hackerrank.com/articles/8039945418-hackerrank-mcp).
