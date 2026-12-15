# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open the **Add MCP server** page.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Juicebox` and open the entry.
5. Select **Add**.
6. Under **Identity**, select **User identity**.
7. Select **Add to Project**. If the button instead says **Continue**, select it, then select **Skip** on **Guardrails**.
8. After **Added to your project** appears, select **View server**. If identity setup did not complete, select **Finish setup** instead.

When it adds the server, Speakeasy discovers Juicebox's authorization server and registers a client automatically. There is no **Client ID** or secret to paste. If registration does not complete, the server remains disabled until you finish setup.

<!-- screenshot: the Juicebox catalog entry with the Identity choice -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**.
2. Open **Sign-in > Credentials** and confirm that an **Each person's own account** credential exists. Installation normally adds it automatically.
3. If a matching credential exists but is off, use **Turn on**. If no matching credential exists, select **Add credential**, choose **Each person's own account**, and select **New from scratch**. Confirm the detected issuer is this value:

   ```text
   https://mcp.juicebox.ai
   ```

   Choose Dynamic Client Registration (DCR). Speakeasy registers the client automatically; there is no client ID or secret to enter.
4. If the server is disabled, open **Settings > General > Availability**, select **Enabled**, and select **Save**.
5. In the confirmation, select **Continue** if prompted.
6. Open the server's **Inspect** tab and select **Connect account**. Sign in to Juicebox if needed. For an organization that enforces SSO, use SSO. Review the requested permissions, select **Approve**, and return to **Inspect**.

Each person authorizes their own Juicebox account. Juicebox limits the connection to data that person can already access. Scopes the client did not request can appear under **Also allow (optional)** and remain unchecked by default.

<!-- screenshot: Juicebox browser authorization showing requested permissions; no account details -->
<!-- screenshot: Settings > Sign-in > Credentials with the Juicebox credential; values redacted -->

### Verify the authenticated connection without changes {#verify-the-authenticated-connection-without-changes}

1. Open the Juicebox server's **Inspect** tab.
2. Search the tool list for `get_schema` and select it. Seeing the tool confirms protocol connectivity and tool loading, but it does not prove an authenticated tool call succeeds.
3. Open **Run** and select **Execute tool**. Do not execute tools that create or modify candidates, tags, agents, shortlists, outreach, or sequences.
4. Confirm that the successful result describes the analytics tables and fields available to your Juicebox account.

A successful `get_schema` result verifies the authenticated connection without changing Juicebox data. If the tool appears but execution fails, treat the connection as unverified and check the Juicebox sign-in, plan and seat eligibility, organization MCP setting, and the account's data access.

This guide covers setup and read-only verification only. For anything beyond it — tool behavior, permissions, plans, and limits — see [Juicebox's MCP documentation](https://docs.juicebox.ai/juicebox-mcp).
