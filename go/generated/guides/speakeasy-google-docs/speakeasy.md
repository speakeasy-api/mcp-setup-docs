# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `Google Docs`.
5. Open **Google Docs** and select **Add**.
6. Under **Identity**, select **User identity** if the identity choice appears.
7. Select **Add to Project** when shown.
8. If the button says **Continue**, select it.
9. If **Guardrails** opens, select **Skip**.
10. When **Setup** opens, continue to [Connect your credentials](#connect-speakeasy-credentials).
11. If the server is added but disabled, select **Finish setup**. This opens **Settings > Sign-in**, where you can add the credential below.
12. If **Added to your project** appears instead, select **View server**.

<!-- screenshot: Google Docs catalogue entry with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy may open credential setup while adding the server. If it does not, open the server's **Settings > Sign-in > Credentials**. Keep an enabled credential that matches this server and `https://accounts.google.com`. If a matching credential is disabled, select **Turn on**. Otherwise, select **Add credential** and configure it:

1. Choose **Each person's own account**.
2. Under **Sign-in**, keep **New from scratch**.
3. Confirm the **Authorization Server** is `https://accounts.google.com`.
4. If **Client type** is shown, select **Manual**.
5. Paste the **Client ID** from [Copy the OAuth credentials](external.md#copy-oauth-credentials) into **Client ID**.
6. Paste the **Client secret** from the same section into **Client secret**. Google requires the secret even if the field is described as optional.
7. Under **Scopes**, enter this value:

   ```
   https://www.googleapis.com/auth/documents
   ```

8. Select **Add credential**.

If the server is still disabled:

1. Open **Settings > General > Availability**.
2. Choose **Enabled**.
3. Select **Save**.
4. If prompted, select **Continue**.

The first time each person uses the server, Google opens an authorization prompt in their browser. They sign in with their own account and approve access to Google Docs. If the app's audience is **External** and in **Testing**, the account must also be listed under [Test users](external.md#configure-oauth-consent).

<!-- screenshot: Sign-in > Credentials with Each person's own account, accounts.google.com, Manual, and the Google Docs scope; values redacted -->

This guide covers setup only. For OAuth behavior and scope details, see [Google's Docs API authorization documentation](https://developers.google.com/workspace/docs/api/auth).
