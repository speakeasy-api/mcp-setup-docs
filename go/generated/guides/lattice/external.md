---
setup_version: 1
---

# Lattice setup

You need **Lattice Integrations Admin** access to create this connection. Each person who uses it needs a Lattice account with access to the data and actions they intend to use; Lattice applies that person's existing permissions.

### Create the custom server {#create-custom-server}

1. In Lattice, open **Admin > Platform > MCP Server**.
2. Select **Add MCP Server**.
3. In the name control shown, enter `Speakeasy AI Control Plane`.
4. Copy the **Client ID** and keep it available. Leave the Client Secret unused; this browser-based connection uses PKCE and does not need one.
5. Select **Done, I've copied my credentials**.
6. Add this value as a redirect URL:

   ```
   {{ gram.oauth.callback_url }}
   ```

7. Select **Add**.
8. Select **Complete**.

Keep the Client ID available for [Connect your credentials](speakeasy.md#connect-speakeasy-credentials).

<!-- screenshot: Lattice custom MCP server creation showing the name control and Redirect URL field; Client ID redacted -->

### Allow the integration {#allow-integration}

Lattice integrations are disabled by default. Check whether the custom connection needs approval:

1. Open **Admin > Platform > MCP Integrations**.
2. If the Speakeasy custom connection appears in the AI-client list, open its dropdown and select **Allowed**.

Only a Lattice admin can change this setting.

<!-- screenshot: Admin > Platform > MCP Integrations with the custom connection set to Allowed -->

### Authorize your account {#authorize-account}

After the Speakeasy administrator finishes [Speakeasy setup](speakeasy.md), each user completes their own connection:

1. Start the Lattice connection from the AI system.
2. Sign in with your Lattice account.
3. Review the requested permissions.
4. Select **Allow**.
5. Ask `Who am I in Lattice?` and confirm the response identifies your Lattice account.

If authentication fails, verify the redirect URL in Lattice and the MCP server URL and Client ID in Speakeasy.

<!-- screenshot: Lattice authorization page with requested permissions and Allow; account details redacted -->
