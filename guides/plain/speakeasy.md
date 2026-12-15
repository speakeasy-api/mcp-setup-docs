# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Plain` in **Search MCP servers...**.
5. Open the **Plain** entry.
6. Select **Add**.
7. In the **Add to Project** dialog, under **Identity**, keep **User Identity** selected.
8. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on the **Guardrails** step.
9. After **Added to your project** appears, select **View server**. If the server was added but held disabled until credentials are set up, select **Finish setup** instead.

Speakeasy normally discovers Plain's Authorization Server and creates a credential automatically. There is no client ID, client secret, or API key to paste.

<!-- screenshot: the Plain catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Look for an enabled Plain credential whose account type is **Each person's own account** and whose Authorization Server is this issuer:

   ```text
   https://signin.auth.plain.com
   ```

   This credential uses per-person OAuth, so each person signs in to their own Plain account. If a matching credential exists, keep it and continue to step 6.
3. If no matching credential is listed, select **Add credential**.
4. Select **Each person's own account** and keep the Plain sign-in detected from this server. Confirm that it uses the Authorization Server from step 2 and requests the scopes `openid offline_access`.
5. Select **Add credential**. Speakeasy registers the OAuth client automatically.
6. If the server is disabled, go to **General > Availability**, select **Enabled**, and select **Save**. Confirm the change, then select **Continue**.

<!-- screenshot: Settings > Sign-in > Credentials with the Plain per-user credential enabled; values redacted -->

### Sign in and verify the workspace {#verify-connected-workspace}

To trigger first sign-in without changing Plain data, ask the connected client to call Plain's `getMyWorkspace` tool. Plain opens in a browser. Sign in with the person's existing Plain account and choose the intended workspace. If the account cannot access that workspace, ask a Plain administrator to grant access or adjust the person's role, then retry.

After sign-in, the client completes the `getMyWorkspace` call. Compare the returned workspace name and ID with the intended workspace. The tool only retrieves the connected workspace identity; it does not create, update, or delete Plain data. The connection has the same Plain role and permissions as that person.

If it returns the wrong workspace, disconnect the person's Plain credential, reconnect it, and choose the intended workspace during browser sign-in.

<!-- screenshot: the getMyWorkspace result, with the workspace name and ID redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Plain's MCP documentation](https://www.plain.com/docs/integrations/mcp-server.md).
