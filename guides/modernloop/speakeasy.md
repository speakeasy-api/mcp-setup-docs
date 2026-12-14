# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open the **Add MCP server** page.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `ModernLoop` in **Search MCP servers...**.
5. Open the **ModernLoop** entry.
6. Confirm that the server URL ends in `/mcp/readonly`. Do not continue if it shows `/mcp` without `/readonly`: that endpoint requests write-capable access and is unsupported by this catalog setup.
7. Select **Add**.
8. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
9. Select **Add to Project**. If the button instead says **Continue**, select it, then select **Skip** on the **Guardrails** step.
10. After **Added to your project** appears, select **View server**. If identity setup did not complete, select **Finish setup** instead.

Speakeasy discovers ModernLoop's authorization server and registers a client automatically. There is no **Client ID** or secret to paste. If registration does not complete, the server remains disabled until you finish setup.

<!-- screenshot: the ModernLoop catalog entry showing the /mcp/readonly server URL and User Identity choice -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**.
2. Open **Sign-in > Credentials** and confirm that an **Each person's own account** credential exists. Installation normally adds it automatically.
3. If the credential is missing, select **Add credential**, choose **Each person's own account**, and complete the guided setup for the detected ModernLoop authorization server.
4. If the server is disabled, open **Settings > General > Availability**, select **Enabled**, and select **Save**.
5. In the confirmation, select **Continue**.
6. Ask the server, `Which ModernLoop user and organization am I connected to?`
7. Confirm that the response identifies the expected user and organization. This check only reads the current connection identity and does not change recruiting data.

When a person first uses the server, they sign in to ModernLoop, review the requested read-only access, and follow ModernLoop's on-screen consent prompts. If ModernLoop shows write access, cancel authorization and confirm that the server URL ends in `/mcp/readonly`.

<!-- screenshot: Settings > Sign-in > Credentials with the ModernLoop credential; values redacted -->

This guide covers setup only. For anything beyond it — tool behavior, access, limits — see [ModernLoop's Platform API description](https://api.modernloop.io/openapi.json).
