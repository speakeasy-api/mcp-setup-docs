# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Neon` in **Search MCP servers...**.
5. Open the **Neon** entry and select **Add**.
6. In **Add to Project**, under **Identity**, keep **User Identity** selected.
7. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on the **Guardrails** step.
8. After **Added to your project** appears, select **View server**. If the server was added but held disabled until credentials are set up, select **Finish setup** instead.

Speakeasy discovers Neon's OAuth server and registers a client automatically. There is no **Client ID**, client secret, or Neon API key to paste.

<!-- screenshot: Neon catalogue entry and Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Check for an enabled Neon credential that matches this server. If one exists, keep it and continue to step 7.
3. If a matching credential exists but is off, use its **Turn on** switch rather than creating another credential, then continue to step 7.
4. If no matching credential exists, select **Add credential**, then choose **Each person's own account**.
5. Keep the Neon sign-in detected from this server.
6. If a matching credential from an earlier Neon connection is available, choose **New from existing** and select it. Otherwise, choose **New from scratch**, then choose **Dynamic Client Registration (DCR)** so Speakeasy can register the client automatically. Select **Add credential**.
7. If the server is disabled, go to **General > Availability**, select **Enabled**, and select **Save**. If prompted to confirm the change, select **Continue**.
8. Open the server's **Inspect** tab. If **Connect account** appears, select it. In the browser, sign in to Neon and check that the return destination belongs to Speakeasy. Choose Neon's read-only scope or equivalent read-only option, then approve access and return to **Inspect**.

Each person signs in with their own Neon account. Their existing Neon permissions determine which projects they can reach, while the read-only authorization prevents writes.

<!-- screenshot: Inspect showing Connect account before Neon authorization; no account details -->
<!-- screenshot: Neon browser authorization showing the Speakeasy return destination and read-only access selected; no account details -->
<!-- screenshot: Settings > Sign-in > Credentials showing an enabled matching Neon credential; values redacted -->

### Verify the authenticated connection without changes {#verify-the-authenticated-connection-without-changes}

Use a disposable, non-production project that contains no sensitive data:

1. Open the Neon server's **Inspect** tab.
2. Search the tool list for `list_projects` and select it. Seeing the tool confirms protocol connectivity and tool loading, but it does not prove an authenticated tool call succeeds.
3. Keep the **Run** tab open and select **Execute tool**. Do not execute `create_project`, SQL, migration, schema-change, branch-management, or any other write-capable tool.
4. Confirm the successful result includes the disposable project's expected name or ID.

A successful `list_projects` result verifies the authenticated connection without creating a resource or modifying a database. If the tool appears but execution fails, treat the connection as unverified and check the Neon sign-in and the account's project access.

This guide covers setup and read-only verification only. For anything beyond it — billing, tool behavior, and limits — see [Neon's MCP server documentation](https://neon.com/docs/ai/neon-mcp-server).
