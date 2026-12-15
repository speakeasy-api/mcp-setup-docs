# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, find Vanta using **Search MCP servers...**.
5. Open the Vanta catalog entry.
6. Under **Select endpoints to include**, select only the endpoint matching the address you use to sign in to Vanta. Your organization's physical location does not determine its Vanta region:
   - `app.vanta.com` (United States):

     ```text
     https://mcp.vanta.com/mcp
     ```

   - `app.eu.vanta.com` (Europe):

     ```text
     https://mcp.eu.vanta.com/mcp
     ```

   - `app.aus.vanta.com` (Australia):

     ```text
     https://mcp.aus.vanta.com/mcp
     ```

7. Keep or change the **Server name**, then click **Continue**.
8. In **Add to Project**, change **No Identity** to **User Identity**.
9. Click **Add to Project**.
10. If a **Guardrails** step appears, finish it or click **Skip for now**.
11. When **Server added successfully** appears, click **Configure MCP settings**.

If the result reads **Added, but disabled until identity is set up.**, click **Finish setup** instead.

<!-- screenshot: Vanta's endpoint-selection screen with only the endpoint matching the organization's region selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find **Identity**. If it already shows **User Identity** with the Vanta provider and automatic configuration is complete, skip to step 5.

1. Select **User Identity**.
2. Under **Choose an identity provider**, confirm that this issuer is selected:

   ```text
   https://api.vanta.com/mcp
   ```

   If another provider is selected, open the picker, search for `api.vanta.com`, and select the issuer ending in `/mcp`.
3. Select **Auto-Configure**.
4. Click **Save**.
5. If the server shows **Disabled**, open **Settings > Danger Zone > Server Availability** and turn on **Enable MCP server**.

The first time each person uses the server, Vanta opens in their browser. Sign in with an active Vanta account and click **Allow**. The tools available to that person follow their existing Vanta role.

<!-- screenshot: Settings > Identity with User Identity, the Vanta issuer, and Auto-Configure selected; user and tenant information redacted -->

This guide covers setup only. For current availability, permissions, capabilities, and troubleshooting, see [Vanta's MCP documentation](https://developer.vanta.com/docs/vanta-mcp).
