# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, find **Mintlify** using **Search MCP servers...**.
5. Open the Mintlify entry and click **Add**. This opens the **Add to Project** dialog.
6. Under **Identity**, select **User identity**.
7. Click **Add to Project**. If the button reads **Continue** instead, click it to open the **Guardrails** step, then click **Skip**, or configure the guardrail and click **Add to Project**.
8. After installation:
   - If the dialog shows **Added to your project**, click **View server** to open the server.
   - If the row says **Added, but disabled until identity is set up**, click **Finish setup**. This opens the server's settings; continue to [Connect your credentials](#connect-speakeasy-credentials).

Speakeasy discovers Mintlify's Authorization Server and registers an OAuth client automatically. There is no client ID or secret to paste. If registration does not complete, Speakeasy keeps the server **Disabled** until you finish setup under **Settings > Sign-in > Credentials**.

<!-- screenshot: Mintlify's catalog entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Check for an enabled Mintlify credential that matches this server. If one exists, keep it and continue to step 7.
3. If a matching credential exists but is off, use its **Turn on** switch rather than creating another credential, then continue to step 7.
4. If no matching credential exists, select **Add credential**, then choose **Each person's own account**.
5. Keep the Mintlify sign-in detected from this server.
6. Choose **New from scratch**, then choose **Dynamic Client Registration (DCR)** so Speakeasy can register the client automatically. Select **Add credential**.
7. If the server is disabled, go to **Settings > General > Availability**, select **Enabled**, and select **Save**. If prompted to confirm the change, select **Continue**.

The first time each person uses the server, they sign in to Mintlify in their browser and authorize access. If sign-in does not return to Speakeasy, check that the Speakeasy hostname is listed in [Mintlify's allowed redirect domains](external.md#allow-speakeasy-redirect-domain).

If edit tools return `insufficient_scope`, the person's Mintlify role does not allow that action. Raising their role later does not update an existing connection: Mintlify applies the added access only to a new connection.

<!-- screenshot: Settings > Sign-in > Credentials showing an enabled matching Mintlify credential; values redacted -->

This guide covers setup only. For tool behavior, publishing, and anything else beyond setup, see [Mintlify's admin MCP documentation](https://www.mintlify.com/docs/ai/mintlify-mcp).
