# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

First, follow [Identify the workspace region](external.md#identify-workspace-region). Then use the matching path below.

#### US workspace

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Intercom` in **Search MCP servers...**.
5. Open the **Intercom** entry and select **Add**.
6. In **Add to Project**, under **Identity**, keep **User Identity** selected.
7. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on the **Guardrails** step.
8. After **Added to your project** appears, select **View server**. If the server was added but held disabled until credentials are set up, select **Finish setup** instead.

<!-- screenshot: Intercom's catalogue entry and Add to Project with User Identity selected -->

#### EU workspace

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **Hosted remotely**.
4. On **New remote MCP server**, enter this value in **MCP server URL**:

   ```text
   https://mcp.eu.intercom.com/mcp
   ```

5. Select **Verify connectivity**.
6. Under **Identity**, select **User identity**.
7. Select **Save**. The server's **Overview** normally opens. If identity setup is incomplete, the server stays disabled and **Settings** opens instead.

<!-- screenshot: New remote MCP server with the EU Intercom URL and User identity selected -->

For either region, Speakeasy discovers Intercom's OAuth server and registers a client automatically. There is no client ID or client secret to paste.

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Check for an enabled Intercom credential that matches this server. If one exists, keep it and continue to step 7.
3. If a matching credential exists but is off, use its **Turn on** switch rather than creating another credential, then continue to step 7.
4. If no matching credential exists, select **Add credential**, then choose **Each person's own account**.
5. Keep the Intercom sign-in detected from this server.
6. If a matching credential from an earlier Intercom connection is available, choose **New from existing** and select it. Otherwise, choose **New from scratch**, then choose **Dynamic Client Registration (DCR)** so Speakeasy can register the client automatically. Select **Add credential**.
7. If the server is disabled, go to **General > Availability**, select **Enabled**, and select **Save**. If prompted to confirm the change, select **Continue**.
8. Open the server's **Inspect** tab. If **Connect account** appears, select it. In the browser, sign in to the intended Intercom workspace. On the Intercom MCP consent page, check that **Redirects to** belongs to Speakeasy before you select **Allow**, then complete Intercom's authorization screen. Return to **Inspect**.

Each person signs in with their own Intercom account. Their existing workspace access limits the tools and data available to them.

<!-- screenshot: Settings > Sign-in > Credentials showing an enabled Intercom DCR credential; account details redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Intercom's MCP documentation](https://developers.intercom.com/docs/guides/mcp).
