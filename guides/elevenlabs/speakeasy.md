# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. Search for ElevenLabs on **MCP Catalog**.
5. Open the ElevenLabs entry and select **Add**.
6. Under **Select endpoints to include**, select one endpoint and clear the others:
   - Global: `https://api.elevenlabs.io/v1/mcp`
   - Enterprise EU isolated environment: `https://api.eu.residency.elevenlabs.io/v1/mcp`
   - Enterprise India isolated environment: `https://api.in.residency.elevenlabs.io/v1/mcp`
   - Enterprise Singapore isolated environment: `https://api.sg.residency.elevenlabs.io/v1/mcp`
7. Select **Continue**.
8. Under **Identity**, select **User identity**.
9. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
10. If the server is added but remains disabled, select **Finish setup**. Otherwise, after **Added to your project** appears, select **View server**.

<!-- screenshot: the ElevenLabs catalog entry with only the organization's endpoint selected and User identity chosen -->

### Connect your credentials {#connect-speakeasy-credentials}

The add flow normally discovers ElevenLabs and creates a Client ID Metadata Document (CIMD) credential automatically. If the server is enabled and its matching credential is configured, continue to verification.

For recovery, open **Settings > Sign-in > Credentials** and find an ElevenLabs credential whose authorization server matches the selected endpoint:

- Global: `https://api.us.elevenlabs.io`
- EU: `https://api.eu.residency.elevenlabs.io`
- India: `https://api.in.residency.elevenlabs.io`
- Singapore: `https://api.sg.residency.elevenlabs.io`

Keep a matching enabled credential. If a matching credential is disabled, select **Turn on**. If none exists:

1. Select **Add credential**.
2. Choose **Each person's own account**.
3. Choose **New from scratch**.
4. Confirm the matching authorization server.
5. Choose **Client ID Metadata Document (CIMD)**.
6. Select **Add credential**.

No API key, client ID, client secret, callback URL, or manually entered scope is required. If the server is disabled after its credential is configured, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, ElevenLabs opens in their browser. Sign in with the account for the selected environment, choose a workspace, review the requested permissions, and select **Authorize**.

<!-- screenshot: Sign-in > Credentials showing the enabled CIMD credential with the matching ElevenLabs authorization server; account and workspace information redacted -->

### Verify the connection {#verify-connection}

1. Open the ElevenLabs server's **Inspect** tab.
2. If **Sign in to see this server's tools** appears, select **Connect account** and complete the ElevenLabs sign-in.
3. Confirm that the **Tools** list appears.

Loading this list sends `tools/list`. It does not generate audio, create content, or spend ElevenLabs generation credits. Do not run a speech, image, video, music, voice-preview, or other generation tool for this check because generations spend workspace credits.

<!-- screenshot: Inspect showing the ElevenLabs Tools list, with account and workspace information redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [ElevenLabs' MCP documentation](https://elevenlabs.io/docs/eleven-api/resources/mcp-server).
