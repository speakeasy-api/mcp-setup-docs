# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, find Dreamdata using **Search MCP servers...**.
5. Open the Dreamdata catalog entry.
6. Click **Add**.
7. In **Add to Project**, change **No Identity** to **User Identity**.
8. Click **Add to Project**.
9. If a **Guardrails** step appears, finish it or click **Skip for now**.
10. When **Server added successfully** appears, click **Configure MCP settings**.

If the result reads **Added, but disabled until identity is set up.**, click **Finish setup** instead.

<!-- screenshot: Dreamdata's Add to Project dialog with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find **Identity**. If it already shows **User Identity** with the Dreamdata provider and automatic configuration is complete, skip to step 5.

1. Select **User Identity**.
2. Under **Choose an identity provider**, confirm that this issuer is selected:

   ```text
   https://authenticate.dreamdata.io/oauth/2.1
   ```

   If another provider is selected, open the picker, search for `authenticate.dreamdata.io`, and select the issuer ending in `/oauth/2.1`.
3. Select **Auto-Configure**.
4. Click **Save**.
5. If the server shows **Disabled**, open **Settings > Danger Zone > Server Availability** and turn on **Enable MCP server**.

The first time each person uses the server, Dreamdata opens in their browser. Sign in with a normal Dreamdata login, grant the required **Read Dreamdata Resources** permission, and grant the optional save permissions only for the capabilities that person needs. If Dreamdata says the client is not recognized, email `mcp-feedback@dreamdata.io` to have it listed, then try again.

<!-- screenshot: Settings > Identity with User Identity, the Dreamdata issuer, and Auto-Configure selected -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Dreamdata's MCP documentation](https://developer.dreamdata.io/mcp/mcp-server).
