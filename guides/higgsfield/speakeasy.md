# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Higgsfield` in **Search MCP servers...**.
5. Open the **Higgsfield** entry.
6. Select **Add**.
7. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
8. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on the **Guardrails** step.
9. After **Added to your project** appears, select **View server**. If the server was added but held disabled until credentials are set up, select **Finish setup** instead.

Speakeasy normally discovers Higgsfield's Authorization Server and creates a credential automatically. There is no **Client ID** or secret to paste.

<!-- screenshot: the Higgsfield catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Check whether an enabled credential for each person's own Higgsfield account is already listed. If it is, keep it and continue to step 6.
3. If no credential is listed, select **Add credential**.
4. Select **Each person's own account** and keep the Higgsfield sign-in detected from this server.
5. Select **Add credential**. Speakeasy registers the OAuth client automatically.
6. If the server is disabled, go to **General > Availability**, select **Enabled**, and select **Save**. Confirm the change, then select **Continue**.

The first time each person uses the server, they sign in with their Higgsfield account and complete Higgsfield's on-screen authorization prompts.

<!-- screenshot: Settings > Sign-in > Credentials with the Higgsfield credential enabled; values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Higgsfield's MCP documentation](https://higgsfield.ai/mcp).
