# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open the **Add MCP server** page.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `ModernLoop` in **Search MCP servers...**.
5. Open the **ModernLoop** entry and select **Add**.
6. In **Select endpoints to include**, choose one endpoint:
   - Keep **Read-only** selected unless users need to change ModernLoop data.
   - To use **Write-capable** instead, clear **Read-only**, confirm that your organization has approved read and write access, and select **Write-capable**.
7. Confirm that the selected choice shows one of these exact URLs:

   ```text
   https://api.modernloop.io/mcp/readonly
   https://api.modernloop.io/mcp
   ```

   Stop if any other endpoint URL appears. It is unsupported by this guide.

8. Continue to **Add to Project** and, under **Identity**, keep **User Identity** selected.
9. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on the **Guardrails** step.
10. After **Added to your project** appears, select **View server**. If the server was added but held disabled until credentials are set up, select **Finish setup** instead.

Speakeasy discovers ModernLoop's authorization server and registers a client automatically. There is no **Client ID** or secret to paste. If registration does not complete, the server remains disabled until you finish setup.

<!-- screenshot: the ModernLoop endpoint chooser with Read-only and Write-capable shown as separate choices -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Check for an enabled ModernLoop credential that matches the selected endpoint. If one exists, keep it and continue to step 7.
3. If a matching credential exists but is off, use its **Turn on** switch rather than creating another credential, then continue to step 7.
4. If no matching credential exists, select **Add credential**, then choose **Each person's own account**.
5. Keep the ModernLoop sign-in detected from this server.
6. If a matching credential for this same endpoint is available, choose **New from existing** and select it. Otherwise, choose **New from scratch**, then choose **Dynamic Client Registration (DCR)** and select **Add credential**.
7. If the server is disabled, go to **General > Availability**, select **Enabled**, and select **Save**. If prompted to confirm the change, select **Continue**.
8. Ask the server, `Which ModernLoop user and organization am I connected to?`
9. Confirm that the response identifies the expected user and organization. This uses ModernLoop's `get_me` identity lookup and does not change recruiting data for either endpoint choice.

The first time each person uses the server, they sign in to ModernLoop and review the requested access. **Read-only** requests read scopes only. **Write-capable** requests read and write scopes. If the consent request does not match the selected access level, cancel authorization and check the endpoint choice.

<!-- screenshot: Settings > Sign-in > Credentials showing an enabled matching ModernLoop credential; values redacted -->
<!-- screenshot: Settings > General > Availability with Enabled selected; values redacted -->

This guide covers setup only. For tool behavior and access details, see [ModernLoop's MCP documentation](https://docs.modernloop.io/mcp/setup).
