---
setup_version: 1
---

# Pigment setup

Use a workspace where Pigment AI is activated. You need a Pigment **Security Administrator**, **Workspace Administrator**, or **Primary Owner** to enable MCP and register the Speakeasy callback, plus permission to configure the intended Speakeasy project. Each person who connects needs their own Pigment account and access to the applications they will use. Allow redirects and popups in the browser for sign-in.

### Review MCP access {#review-mcp-access}

Before enabling MCP, review the access already granted in Pigment:

- Confirm intended users have the **Use AI Agents** permission for each application they need through MCP. Without it, MCP tool calls on that application fail.
- Check normal Pigment permissions and access rights, especially for sensitive data. MCP does not grant any additional access.
- Check each block's **AI data access** setting. Turn it off when the block's data must not be available through MCP.

Pigment starts each person in default, or public, mode. This mode provides read-only tools for exploring and analyzing applications. Advanced mode is optional, is off by default, and is not needed to verify this connection. Once MCP is enabled and a connector uses the workspace URL, all workspace members can connect, subject to their Pigment permissions and access rights.

<!-- screenshot: the relevant Pigment access controls, with workspace, application, user, and business data obscured -->

### Enable MCP and copy the workspace endpoint {#enable-mcp-and-copy-endpoint}

1. Open the Pigment workspace you want to connect.
2. Select **Settings** from the sidebar.
3. Select **Integrations**, then open the **MCP** tab.
4. Turn on **MCP (Model Context Protocol)**.
5. Copy the generated **MCP endpoint URL**. You will enter it in Speakeasy.

Use only the endpoint generated for this workspace. Every other workspace needs its own endpoint and connector. Test and Deploy environments also need separate endpoints and connectors.

<!-- screenshot: Settings > Integrations > MCP with MCP enabled; obscure the generated endpoint and workspace details -->

### Register the Speakeasy callback {#register-speakeasy-callback}

Pigment must allow the Speakeasy callback before Dynamic Client Registration and sign-in can finish.

1. In **Workspace Settings > Integrations > MCP**, add a new MCP client.
2. Choose **Static URL**.
3. Paste the callback shown in the Pigment setup wizard. If you are following the manual path, use:

   ```text
   {{ gram.oauth.callback_url }}
   ```

4. Finish adding the client, then return to Speakeasy.

Use the exact static callback. Pigment also offers **Dynamic URL** patterns that can allow every URL below a path, but that broader pattern is not needed for Speakeasy.

<!-- screenshot: Workspace Settings > Integrations > MCP with the add-client form showing Static URL and the Speakeasy callback; obscure the workspace endpoint, unrelated clients, and organization details -->
