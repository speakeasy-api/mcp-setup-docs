---
research_version: 1
slug: pigment
researched_at: "2026-12-18T06:00:30Z"
---

# Pigment — Research Dossier

## Server facts

- Pigment provides a hosted MCP server that lets Pigment users access Pigment through external AI systems. Each person authenticates with their own Pigment account, and their existing permissions and access rights continue to apply. MCP grants no additional access. [MCP Server, observed 2026-12-18]
- Pigment AI must be activated for the workspace before its MCP server is available. A Security Administrator, Workspace Administrator, or Primary Owner can enable MCP. [MCP Server, observed 2026-12-18]
- The administrator opens the workspace, selects **Settings > Integrations**, opens the **MCP** tab, and turns on **MCP (Model Context Protocol)**. Pigment then generates a unique **MCP endpoint URL**. [MCP Server, observed 2026-12-18]
- The endpoint is workspace-specific. Every additional workspace needs its own endpoint URL and connector, and Test and Deploy environments also need separate endpoint URLs and connectors. The public documentation does not publish an endpoint hostname or path that can safely replace the generated value. [MCP Server, observed 2026-12-18]
- Pigment documents OAuth 2.1 with Dynamic Client Registration (DCR) for custom MCP clients. API keys and other authentication methods are not supported. The client callback must be registered in Pigment before authorization can finish. No administrator-created client ID or client secret is required. [Connect custom MCP Clients, observed 2026-12-18]
- The paired Speakeasy catalogue entry accepts the generated workspace endpoint and uses per-user OAuth with DCR. The remote is tenanted because the endpoint is generated separately for every workspace. [paired catalogue and guided-setup implementation for GRW-589, observed 2026-12-18]
- Pigment's default mode, also called public mode, provides read-only tools for finding applications, blocks, and boards, understanding metric structure, and retrieving metric and list data. Advanced mode is off by default and adds read and write modeling tools when a user enables it under **Settings > Advanced features > Enable advanced tools on MCP server**. Setup and verification use the default read-only posture; advanced mode is not required. [Supported tools, observed 2026-12-18]
- MCP tool availability never overrides Pigment permissions. The **Use AI Agents** permission controls whether a person can use MCP tools in an application. A block's **AI data access** setting controls whether its data can be accessed through MCP. Administrators should review access rights before enabling MCP, especially for sensitive blocks. Once MCP is enabled and a connector has been created with the workspace URL, all workspace members can connect, subject to those permissions and access rights. [MCP Server and Supported tools, observed 2026-12-18]
- Pigment records MCP sign-ins, credential use, MCP enablement changes, callback URL changes, and first-time client connections in its Audit Logs API. This is operational context rather than a first-connection step. [MCP Server and Connect custom MCP Clients, observed 2026-12-18]
- Pigment publishes optional Skills for AI systems. Pigment recommends Skills when users enable advanced mode, but Skills are not required for the default read-only first connection and are outside this setup walkthrough. [Supported tools and Pigment AI Plugins, observed 2026-12-18]

## Credential flow

Speakeasy uses per-user OAuth and DCR. The administrator does not create or copy a client ID or client secret. The generated workspace MCP endpoint supplies the discovery context; each person later signs in with their own Pigment account.

Pigment requires the Speakeasy callback to be registered before DCR and sign-in can finish. In **Workspace Settings > Integrations > MCP**, the administrator adds an MCP client and registers `{{ gram.oauth.callback_url }}`. Pigment offers two allowlisting modes: **Static URL** matches one exact callback path, while **Dynamic URL** matches every URL beginning with a supplied path, such as a path ending in `/*`. Speakeasy has one exact callback, so the guide uses **Static URL** and does not broaden the allowlist. [Connect custom MCP Clients, observed 2026-12-18]

The guided setup shows the rendered callback after the administrator enters the generated workspace endpoint. The administrator registers that callback in Pigment, returns to the wizard, and only then lets Speakeasy finish DCR. The manual path uses the same template callback and DCR method. There is no client ID or secret to paste.

## Console walkthrough

### Review MCP access {#review-mcp-access}

Before enabling MCP, verify the workspace's existing access rights, the **Use AI Agents** permission for intended applications, and **AI data access** for blocks that should be available. MCP preserves existing Pigment access and grants none of its own. Keep sensitive blocks unavailable to MCP by turning off their AI data access, or prevent an application from being available by removing **Use AI Agents** from its users. Verification stays in default/public read-only mode; advanced mode is optional and off by default. [MCP Server and Supported tools, observed 2026-12-18]

Screenshot note: capture the relevant Pigment access controls without exposing workspace, application, user, or business data. The public MCP article confirms the controls but does not document one shared navigation path for both.

### Enable MCP and copy the workspace endpoint {#enable-mcp-and-copy-endpoint}

In the intended workspace, select **Settings** from the sidebar. Select **Integrations**, open the **MCP** tab, and turn on **MCP (Model Context Protocol)**. Copy the generated **MCP endpoint URL**. Use only the URL generated for this workspace; another workspace or Test or Deploy environment requires its own endpoint and connector. A Security Administrator, Workspace Administrator, or Primary Owner must perform this step. [MCP Server, observed 2026-12-18]

Screenshot note: capture **Settings > Integrations > MCP** with MCP enabled, but obscure the generated endpoint and workspace details.

### Register the Speakeasy callback {#register-speakeasy-callback}

In **Workspace Settings > Integrations > MCP**, add a new MCP client. Choose **Static URL** and register the exact callback shown by Speakeasy. In the manual path, the callback is `{{ gram.oauth.callback_url }}`. Save or activate the client before returning to Speakeasy for DCR and sign-in. Do not use a **Dynamic URL** pattern because the exact callback is known. [Connect custom MCP Clients, observed 2026-12-18]

Screenshot note: capture the add-client form with **Static URL** and the Speakeasy callback visible; obscure the generated workspace endpoint, unrelated clients, and organization details.

## Speakeasy setup

Use the paired Pigment catalogue entry and guided setup. Under **MCP Gateway > MCP**, select **Add new**, choose **From the catalog**, find Pigment, and add it with **User identity**. In the Pigment-specific wizard, enter the generated endpoint from {#enable-mcp-and-copy-endpoint}. Copy the rendered callback, complete {#register-speakeasy-callback}, then return to let Speakeasy discover the authorization server and complete DCR. Sign in with the intended Pigment account and test the connection in default/public read-only mode.

The manual and recovery path uses the same catalogue entry and workspace endpoint. In **Settings > Sign-in > Credentials**, keep an enabled matching per-user credential. If none exists, add **Each person's own account**, choose **New from scratch**, and choose **Dynamic Client Registration (DCR)**. No client ID or secret is entered. If setup is complete but the server is disabled, enable it under **Settings > General > Availability**. Callback errors return to {#register-speakeasy-callback}; authorization or missing-data failures return to {#review-mcp-access} and the workspace endpoint check.

Use the fixed Speakeasy anchors `#add-server-in-speakeasy` and `#connect-speakeasy-credentials`. Start `speakeasy.md` with `## Guided setup (recommended) {#guided-setup}` because the guide is paired with a provider-specific wizard.

## Research limitations

- No authenticated Pigment workspace was available, so no generated workspace ID was observed. Pigment's official documentation establishes that the endpoint is generated per workspace; a direct unauthenticated request to `https://pigment.app/api/mcp/public/test` reached a server identifying itself as Pigment and returned `405 Method Not Allowed` with `POST, DELETE` allowed, confirming the routed endpoint shape without registering a client or using a real workspace ID. The guide still tells the reader to copy the generated value and never invents an ID.
- OAuth discovery and registration could not be probed without a generated workspace endpoint. Pigment's custom-client documentation is controlling evidence for OAuth 2.1 and DCR; the paired catalogue implementation must remain consistent with it.
- Pigment's public custom-client article confirms the path, **Static URL**, and **Dynamic URL**, but does not publish every button label in the add-client dialog. The guide avoids inventing a final button label.
- The public documentation does not state a named transport. `streamable-http` in metadata follows the paired catalogue remote; it must change with the paired entry if that implementation changes.
- The public documentation does not publish a fixed authorization-server issuer. The guide relies on discovery from the generated endpoint and does not invent one.
- Default/public mode is documented as read-only. Advanced mode can expose write tools but is per-user, off by default, and outside first-connection verification.

## Operator decisions

- Use slug `pigment` and title `Pigment`.
- Set `speakeasy_add_server: catalog` because GRW-589 is paired with a catalogue entry and guided setup.
- Represent the generated remote in metadata as `https://pigment.app/api/mcp/public/{id}` with `tenanted: true`; prose always instructs the reader to paste the exact generated URL and never to construct or hardcode an ID.
- Use one authentication option, `oauth-dcr`, with `client_registration: dynamic` and `upstream_setup: provider-steps` because the administrator must enable MCP, copy the endpoint, and register the callback in Pigment.
- Use an exact **Static URL** callback rather than Pigment's broader dynamic-prefix option.
- Verify in default/public read-only mode. Do not require advanced mode or Pigment Skills for first connection.

## Provenance

- **MCP Server:** https://kb.pigment.com/docs/mcp-server-1.md — Pigment AI prerequisite, administrative roles, current enablement path, generated per-workspace endpoint, per-user permissions, **Use AI Agents**, **AI data access**, audit events, and troubleshooting. Observed 2026-12-18.
- **Connect custom MCP Clients:** https://kb.pigment.com/docs/connect-a-custom-application.md — OAuth 2.1, DCR, unsupported API keys, callback registration path, and static versus dynamic allowlisting. Observed 2026-12-18.
- **Supported tools:** https://kb.pigment.com/docs/supported-tools.md — default/public read-only mode, optional advanced read/write mode, advanced-mode path, permission boundaries, and Skills recommendation. Observed 2026-12-18.
- **Pigment AI Plugins:** https://github.com/gopigment/ai-plugins — official Pigment Skills repository and the distinction between Skills and the separately connected MCP server. Observed 2026-12-18.
- **Pigment hosted endpoint:** `https://pigment.app/api/mcp/public/test` — an unauthenticated `GET` reached a server identifying itself as Pigment and returned `405 Method Not Allowed` with `POST, DELETE` allowed, confirming the routed template without using a workspace ID. Observed 2026-12-18.
- **Speakeasy setup doctrine:** `doctrine/speakeasy-setup.md` — catalogue installation, DCR recovery, callback rendering, and fixed Speakeasy anchors. Observed 2026-12-18.
- **Paired catalogue and guided-setup implementation:** GRW-589 — catalogue install path, generated endpoint input, per-user DCR, and provider-specific wizard. Observed 2026-12-18.
