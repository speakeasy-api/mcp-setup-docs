---
research_version: 1
slug: clay
researched_at: "2026-12-12T02:31:46Z"
---

# Clay — Research Dossier

## Source ruling

Clay's official [Connect to Clay MCP](https://university.clay.com/docs/connect-to-clay-mcp) guide is the primary setup source. It establishes the hosted endpoint, open dynamic client registration, registration limits, credential reuse, account requirements, and the Clay administrator policy that permits unlisted clients. Live observations of Clay's protected-resource and authorization-server metadata establish the OAuth endpoints, scope, and PKCE support.

The paired Speakeasy catalogue entry establishes the catalogue-first install path. The uncommitted Clay catalogue wizard in the sibling `aicp` repository establishes the guided path and its automatic registration, enabled-credential reuse, browser sign-in, and connection-test behavior. `doctrine/speakeasy-setup.md` establishes the Speakeasy-side flow and fixed anchors.

## Server facts

- Clay's hosted MCP endpoint is `https://api.clay.com/v3/mcp` and uses Streamable HTTP. [Clay integration guide; endpoint metadata]
- The endpoint is an OAuth protected resource. Its protected-resource metadata identifies `https://api.clay.com/v3/mcp` as the resource, names `https://api.clay.com` as the issuer and authorization server, and advertises the `mcp` scope. [Protected-resource metadata]
- Authorization-server metadata publishes `https://app.clay.com/oauth/authorize`, `https://api.clay.com/oauth/token`, and `https://api.clay.com/oauth/register`; it supports dynamic client registration and PKCE `S256`. Public registration uses the `mcp` scope. [Authorization-server metadata; Clay integration guide]
- Clay allows RFC 7591 dynamic client registration without prior Clay approval. There is no upstream OAuth client for the administrator to create and no client ID or client secret to copy into Speakeasy. [Clay integration guide]
- Registration is limited per source IP to a burst of four requests, with ten requests refilling per hour. A `429` response includes `Retry-After`. Register once per installation, then cache and reuse the issued client credentials. [Clay integration guide]

## Credential flow

### Allow the Speakeasy client {#allow-speakeasy-client}

1. A Clay administrator opens `https://app.clay.com`, then from the workspace homepage sidebar selects **Agent users**.
2. The administrator opens **Allowed MCP clients** and enables **Unknown** (`Use this for any other MCP client not listed above`). This policy allows dynamically registered clients.
3. Speakeasy discovers Clay's OAuth metadata and dynamically registers one client for the installation with scope `mcp`.
4. Speakeasy retains and reuses that client. An existing Clay credential or registered client must be reused when reconnecting rather than triggering another registration.
5. Each person signs in with their own Clay account and authorizes access. The authorizing person must be a member of the Clay workspace.

Clay checks the **Unknown** policy on every token issuance. Turning it off blocks new authorizations and refresh-token exchanges for dynamically registered clients, including an existing Speakeasy installation. [Clay integration guide]

## Speakeasy path

- `speakeasy_add_server: catalog` selects the paired Clay catalogue entry after it ships. Until the catalogue entry and Clay-specific wizard are available in a deployment, use **Hosted remotely**. The standard catalogue flow uses **Continue**, then **Skip** on **Guardrails**. It may open the provider **Setup** wizard automatically; otherwise its result is **Added to your project** followed by **View server**. [Paired catalogue entry; AICP dashboard repository observation]
- The Clay catalogue wizard is the recommended path when it is available in the deployment. It checks the Clay administrator policy at homepage sidebar **Agent users** > **Allowed MCP clients** > **Unknown**, links to Clay's policy documentation, explains that this policy permits dynamically registered clients and that disabling it blocks sign-in and token refresh, then reports automatic registration for scope `mcp` or reuse of a matching enabled credential for the endpoint. A disabled credential or one for another endpoint is not reused. If automatic registration is missing, the wizard links to identity settings so the operator can turn on the matching Clay credential or add one with **Dynamic Client Registration (DCR)**, then return to **Setup**. It also presents Clay's registration limit and `Retry-After` recovery. It opens browser sign-in and tests the connection by initializing it and listing tools without calling any tool. [AICP Clay wizard repository observation; Clay integration guide]
- Select **User Identity** because each person authorizes with their own Clay account. [Clay integration guide; Speakeasy doctrine]
- The **Hosted remotely** fallback accepts **Display name (optional)** and **MCP server URL**. Select **Verify connectivity** before **User Identity** appears, leave **Guardrails** off, then select **Save**. [AICP dashboard repository observation]
- In **Settings > Sign-in > Credentials**, keep a matching Clay credential when it is enabled. If it is off, use its **Turn on** switch before creating another. Only when no matching credential exists, select **Add credential** > **Each person's own account**, enter the required credential **Name**, then choose **New from existing** when a matching credential from an earlier Clay sign-in is available or choose **New from scratch** and **Dynamic Client Registration (DCR)** otherwise. [Clay integration guide; AICP dashboard repository observation]
- If registration returns `429`, wait for the duration in the `Retry-After` response before retrying. Do not repeatedly remove and recreate the credential. [Clay integration guide]
- If incomplete identity setup leaves the server disabled, recover it at **Settings > General > Availability**: select **Enabled**, select **Save**, then select **Continue** if the confirmation appears. [AICP dashboard repository observation]

## Rendered-fact provenance

- `external.md` Clay entry URL, administrator policy, workspace membership, no upstream client creation, and the effect of disabling **Unknown**: Clay integration guide and AICP Clay wizard repository observation.
- `speakeasy.md` endpoint, automatic registration, credential reuse, per-IP registration limit, `Retry-After`, individual sign-in, and workspace membership: Clay integration guide and OAuth metadata.
- `speakeasy.md` guided setup, catalogue-first and hosted-remote fallback flows, catalogue success and Guardrails controls, automatic registration, enabled-credential reuse, browser sign-in, connection testing, credential recovery, and disabled-state recovery: paired catalogue entry and AICP dashboard repository observations.

## Open questions

None for first connection.

## Provenance

- `https://university.clay.com/docs/connect-to-clay-mcp` — observed `2026-12-12T01:47:56Z`; hosted MCP URL, open RFC 7591 registration without approval, `mcp` registration scope, registration rate limits and `Retry-After`, register-once credential reuse, Clay admin policy path and behavior, workspace membership, and individual authorization.
- `https://api.clay.com/v3/mcp` — observed `2026-12-12T01:47:56Z`; hosted Streamable HTTP MCP endpoint.
- `https://api.clay.com/.well-known/oauth-protected-resource/v3/mcp` — observed `2026-12-12T01:47:56Z`; resource identifier, authorization server, and supported `mcp` scope.
- `https://api.clay.com/.well-known/oauth-authorization-server` — observed `2026-12-12T01:47:56Z`; issuer, authorization endpoint, token endpoint, dynamic registration endpoint, and PKCE `S256` support.
- Paired Speakeasy Clay catalogue entry — observed `2026-12-12T01:47:56Z`; catalogue presence and catalogue-first Add path.
- AICP repository observation at `client/dashboard/src/pages/catalog/provider-setup/provider-data.ts`, `ProviderTasks.tsx`, `ConnectionTask.tsx`, and `state.ts` — observed `2026-12-12T02:31:46Z`; Clay guided setup sequence, `https://app.clay.com` entry action, administrator policy copy, automatic registration and matching-enabled-credential reuse, browser sign-in, and connection testing.
- AICP repository observation at `client/dashboard/src/pages/mcp/x/setup/provider-setup.ts` and `useProviderConnection.ts` — observed `2026-12-12T02:31:46Z`; Clay catalogue identity, fixed endpoint, standard DCR ownership, sign-in, and tool-list connection test.
- AICP dashboard repository observation at `client/dashboard/src/pages/catalog/AddServerDialog.tsx`, `CatalogGuardrailsPhase.tsx`, `client/dashboard/src/pages/sources/remote-mcp/CreateRemoteMcp.tsx`, `client/dashboard/src/pages/mcp/x/tabs/settings/sections/authentication/CredentialsSection.tsx`, and `client/dashboard/src/pages/mcp/x/tabs/settings/sections/VisibilitySection.tsx` — observed `2026-12-12T02:31:46Z`; standard catalogue success, Guardrails controls, hosted-remote form, credential choices, matching enabled credential reuse, and **Settings > General > Availability** recovery.
- `doctrine/speakeasy-setup.md` — observed `2026-12-12T01:47:56Z`; fixed setup anchors and identity mode.
