# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

Take the guesswork out of connecting Lattice to your agents. Speakeasy guides you through creating the Lattice MCP server, registering the exact redirect URL, entering the Client ID, and testing the connection.

In the MCP Catalog, find **Lattice** and click **Add**. Select **User Identity** to start guided setup.

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Click **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, find **Lattice** using **Search MCP servers...**.
5. Open its entry and click **Add**.
6. In the **Add to Project** dialog, under **Identity**, select **User Identity**.
7. Click **Add to Project**. If the dialog offers a **Guardrails** step, finish it or click **Skip for now**.

Lattice requires a client registered by hand, so the server stays **Disabled** until setup is complete. Choose **Finish setup** to continue with the guided flow, or use the manual identity steps below.

<!-- screenshot: Lattice's catalog entry in Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find **Identity**.

1. Select **User Identity**.
2. Under **Choose an identity provider**, confirm that this issuer is selected:

   ```text
   https://api-auth.latticehq.com
   ```

   It may be badged **Will be created**. If no provider or a different one is selected, open the picker, search for `api-auth.latticehq.com` in **Search identity providers…**, and choose it.
3. Under the provider, choose **Manual**.
4. Paste the **Client ID** from [Create the custom server](external.md#create-custom-server) into **Client ID**.
5. Leave **Client secret** blank. Lattice supports this browser-based connection with PKCE.
6. Open **Advanced** and enter this space-separated value in **Scope**:

   ```
   offline_access mcp:employees.read mcp:feedback.read mcp:feedback.write mcp:goals.read mcp:goals.write mcp:grow.read mcp:meetings.read mcp:reviews.read mcp:reviews.write mcp:surveys.read mcp:updates.read mcp:updates.write
   ```

7. Click **Save**.

This section does not show the redirect URI. Lattice accepts the connection only if [Create the custom server](external.md#create-custom-server) registered `{{ gram.oauth.callback_url }}`.

Then turn the server on:

1. In **Settings**, open **Danger Zone**.
2. Under **Server Availability**, turn on **Enable MCP server** so it shows **Enabled**.

Each person then follows [Authorize your account](external.md#authorize-account) the first time they use the server.

<!-- screenshot: Settings > Identity with the Lattice provider and Manual selected; Client ID redacted -->

This guide covers setup only. For tool behavior, permissions, and troubleshooting, see [Lattice's MCP FAQs](https://help.lattice.com/en-us/articles/15850155-lattice-mcp-server-faqs).
