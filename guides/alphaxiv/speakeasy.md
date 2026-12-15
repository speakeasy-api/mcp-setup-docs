# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `alphaXiv`.
5. Open the **alphaXiv** entry for `https://api.alphaxiv.org/mcp/v1`.
6. Select **Add**. If **Select endpoints to include** appears, keep `https://api.alphaxiv.org/mcp/v1` selected, then select **Continue**.
7. In the **Add to Project** dialog, under **Identity**, keep **User identity** selected.
8. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
9. If the server is added but remains disabled because identity setup did not finish, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project** appears, select **View server**.

When it adds the server, Speakeasy discovers alphaXiv's authorization server and configures automatic client registration. There is no **Client ID** or secret to paste.

<!-- screenshot: the alphaXiv catalog entry in Add to Project with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the alphaXiv credential while adding the server. It should use **Each person's own account**, authorization server `https://api.alphaxiv.org/auth`, and **Dynamic Client Registration (DCR)**. alphaXiv advertises the `email` and `profile` scopes. There is no client ID or secret to enter.

If automatic setup did not finish:

1. Open **Settings > Sign-in > Credentials**.
2. Find the credential that matches the alphaXiv server, `https://api.alphaxiv.org/auth`, and **Dynamic Client Registration (DCR)**.
3. Keep an enabled match. If the match is disabled, select **Turn on**.
4. If there is no match, select **Add credential**.
5. Choose **Each person's own account**, then **New from scratch**.
6. Confirm the authorization server is `https://api.alphaxiv.org/auth`.
7. Choose **Dynamic Client Registration (DCR)** and leave **Scopes** empty so Speakeasy requests the scopes advertised by alphaXiv at sign-in. No client ID or secret is required.
8. Finish adding the credential.
9. If the server is still disabled, open **Settings > General > Availability**.
10. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, they sign in with their alphaXiv account. They can then use read-only tools such as `discover_papers` to find research papers and `get_paper_content` to read a paper.

<!-- screenshot: Sign-in > Credentials showing the alphaXiv credential, values redacted -->

This guide covers setup only. For tool behavior, quotas, API-key use, and protocol details, see [alphaXiv's MCP Server Documentation](https://www.alphaxiv.org/docs/mcp).
