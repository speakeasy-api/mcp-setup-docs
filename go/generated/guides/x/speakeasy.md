# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `X` in **Search MCP servers...**.
5. Open the X catalog entry and click **Add**. This opens the **Add to Project** dialog.
6. Under **Identity**, select **Shared credential**.
7. Under **Static credential**, select **Bearer**. Leave **Prefix** set to `Bearer`.
8. In **Token**, paste the [**Bearer Token**](external.md#copy-bearer-token) you saved. Paste the token only, without `Bearer ` in front of it. Speakeasy adds the prefix and sends the value as the `Authorization` header.
9. Click **Add to Project**. If the button reads **Continue** instead, click it to open the **Guardrails** step, then click **Skip**, or set up the guardrail and click **Add to Project**.
10. When the dialog shows **Added to your project**, click **View server** to open the server.

<!-- screenshot: the X Add to Project dialog with Shared credential and Bearer selected, token redacted -->

### Connect your credentials {#connect-speakeasy-credentials}

The Bearer Token you entered in the **Add to Project** dialog is already the server's credential. To confirm it, open **Settings > Sign-in** and check **Credentials**. If a credential is listed, you do not need to paste the token again.

If no credential is listed:

1. Under **Credentials**, click **Add credential**.
2. Select **Static credential** and enter a name for the credential.
3. Leave **Header name** set to `Authorization`. In **Value for Authorization**, enter `Bearer ` followed by the [**Bearer Token**](external.md#copy-bearer-token). Leave **Secret: stored encrypted, never shown** selected.
4. Click **Add credential**.
5. If the server shows **Disabled**, open **Settings > General**. Under **Availability**, select **Enabled** and click **Save**, then click **Continue** to confirm.

<!-- screenshot: Settings > Sign-in showing the X credential, with the token redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [X's MCP documentation](https://docs.x.com/tools/mcp).
