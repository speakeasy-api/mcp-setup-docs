# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open the **Add MCP server** page.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Fathom` in **Search MCP servers...**.
5. Open the **Fathom** entry.
6. Select **Add**.
7. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
8. Select **Continue**.
9. If the **Guardrails** step is offered, select **Add to Project** to add its recommended policy or **Skip** to finish without one.
10. After **Added to your project** appears, select **View server**. If identity setup did not complete, select **Finish setup** instead.

When it adds the server, Speakeasy discovers Fathom's authorization server and registers a client automatically. There is no **Client ID** or secret to paste. If registration does not complete, the server remains disabled until you finish setup.

<!-- screenshot: the Fathom catalog entry with the Identity choice -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**.
2. Open **Sign-in > Credentials** and confirm that an **Each person's own account** credential exists. Installation normally adds it automatically.
3. If the credential is missing, select **Add credential**, choose **Each person's own account**, and complete the guided setup for the detected Fathom authorization server.
4. If the server is disabled, open **Settings > General > Availability**, select **Enabled**, and select **Save**.
5. In the confirmation, select **Continue**.

When a person first uses the server, they sign in to Fathom with the account whose meeting data should be available and complete Fathom's on-screen authorization prompts.

<!-- screenshot: Settings > Sign-in > Credentials with the Fathom credential; values redacted -->

This guide covers setup only. For anything beyond it — tool behavior, access, limits — see [Fathom's MCP documentation](https://developers.fathom.ai/mcp-docs).
