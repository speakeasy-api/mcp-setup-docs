---
setup_version: 1
---

# BambooHR setup

You need a BambooHR administrator to configure access and a BambooHR developer portal account to create the OAuth application. Each person who uses the connection needs a BambooHR account with permission to access the intended data and actions. BambooHR's hosted MCP server is in beta.

### Enable AI Connectors {#enable-ai-connectors}

BambooHR currently applies this control to its prebuilt connectors and says it is extending the control to MCP access more broadly. Configure it now so the intended access levels are ready.

1. In BambooHR, open **Settings > Apps**.
2. Find **AI Connectors** and enable it.
3. Under **Give access to**, choose the audience approved by your organization: **admins only**, **specific access levels**, or **all employees**.
4. If you chose **specific access levels**, include every access level that should use this connection.

<!-- screenshot: Settings > Apps with AI Connectors enabled and the selected audience; organization details obscured -->

### Register the OAuth application {#register-oauth-application}

1. Open the [BambooHR developer portal](https://developers.bamboohr.com/login) and create a free account if needed.
2. Create an application. BambooHR's public documentation does not publish stable navigation labels for this part of the portal.
3. Set the application's redirect URI to this exact value:

   ```text
   {{ gram.oauth.callback_url }}
   ```

   The redirect URI must match exactly during sign-in, including capitalization and any trailing slash.

4. Request the `mcp` and `offline_access` scopes.
5. Add only the entity scopes your organization approves for this connection. BambooHR lists `employees`, `time_off`, `payroll`, and `benefits` as examples; the required set depends on the data the connection may use.
6. Save the application.
7. Copy the **Client ID** and client secret. Keep the client secret secure and available for [Speakeasy setup](speakeasy.md).

<!-- screenshot: BambooHR developer application with the redirect URI and approved scopes; Client ID and secret redacted -->

### Authorize and check the connection {#authorize-and-check}

After the Speakeasy administrator finishes [Speakeasy setup](speakeasy.md), each person completes their own connection:

1. When first prompted by the connected server, start BambooHR sign-in.
2. Sign in on BambooHR's page.
3. Review the requested access and approve it.

For guided setup, the administrator selects **Test connection** once in the setup wizard. The test initializes the connection and lists available tools without calling a tool. Ordinary users sign in when prompted; they do not go through **Setup** or repeat the wizard test.

For manual setup, verify the connection from the server's **Inspect** tab:

1. Select **Connect account** if prompted, then finish BambooHR sign-in.
2. Find `calculate_date` and select **Run**.
3. Enter a harmless date-calculation request using the inputs shown by the tool, then select **Execute tool**.
4. Confirm that the tool returns a structured date result. `calculate_date` is a utility that does not access BambooHR data.

<!-- screenshot: successful BambooHR connection test with credential values and organization details obscured -->
