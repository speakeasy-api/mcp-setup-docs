# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Higgsfield` in **Search MCP servers...**.
5. Open the **Higgsfield** entry.
6. Select **Add**.
7. In the **Add to Project** dialog, keep **User Identity** selected, then select **Continue**.
8. If the **Guardrails** step appears, select **Skip**.
9. After **Added to your project** appears, select **View server**. If the server was added but disabled because its credentials need attention, select **Finish setup** instead.

Speakeasy can discover Higgsfield's Authorization Server and register a Client automatically. There is no **Client ID** or secret to paste.

<!-- screenshot: the Higgsfield catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Check the **Credentials** list. If a credential for each person's own Higgsfield account is already listed, keep it and skip to step 7.
3. If no credential is listed, select **Add credential**.
4. Choose **Each person's own account**, then keep **New from scratch** selected.
5. Confirm that Speakeasy detected Higgsfield's Authorization Server from the server. Keep the detected server and automatic Client registration settings.
6. Select **Add credential**.
7. If the server is disabled, go to **General > Availability**, choose **Enabled**, and select **Save**. In the confirmation dialog, select **Continue**.

The first time each person uses the server, they sign in with their Higgsfield account and complete Higgsfield's on-screen authorization prompts.

<!-- screenshot: Settings > Sign-in > Credentials showing the Higgsfield credential; values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Higgsfield's MCP documentation](https://higgsfield.ai/mcp).
