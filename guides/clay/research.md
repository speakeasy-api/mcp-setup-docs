---
research_version: 1
slug: clay
researched_at: "2026-12-12T01:47:56Z"
---

# Clay — Research Dossier

## Source ruling

Clay's official [Connect to Clay MCP](https://university.clay.com/docs/connect-to-clay-mcp) guide is the primary setup source. It establishes the hosted endpoint, open dynamic client registration, registration limits, credential reuse, account requirements, and the Clay administrator policy that permits unlisted clients. Live observations of Clay's protected-resource and authorization-server metadata establish the OAuth endpoints, scope, and PKCE support.

The paired Speakeasy catalog entry establishes the catalog-first install path. `doctrine/speakeasy-setup.md` establishes the Speakeasy-side flow and fixed anchors.

## Server facts

- Clay's hosted MCP endpoint is `https://api.clay.com/v3/mcp` and uses Streamable HTTP. [Clay integration guide; endpoint metadata]
- The endpoint is an OAuth protected resource. Its protected-resource metadata identifies `https://api.clay.com/v3/mcp` as the resource, names `https://api.clay.com` as the issuer and authorization server, and advertises the `mcp` scope. [Protected-resource metadata]
- Authorization-server metadata publishes `https://app.clay.com/oauth/authorize`, `https://api.clay.com/oauth/token`, and `https://api.clay.com/oauth/register`; it supports dynamic client registration and PKCE `S256`. Public registration uses the `mcp` scope. [Authorization-server metadata; Clay integration guide]
- Clay allows RFC 7591 dynamic client registration without prior Clay approval. There is no upstream OAuth client for the administrator to create and no client ID or client secret to copy into Speakeasy. [Clay integration guide]
- Registration is limited per source IP to a burst of four requests, with ten requests refilling per hour. A `429` response includes `Retry-After`. Register once per installation, then cache and reuse the issued client credentials. [Clay integration guide]

## Credential flow

### Allow the Speakeasy client {#allow-speakeasy-client}

1. A Clay administrator opens the workspace homepage sidebar and selects **Agent users**.
2. The administrator opens **Allowed MCP clients** and enables **Unknown** (`Use this for any other MCP client not listed above`). This policy allows dynamically registered clients.
3. Speakeasy discovers Clay's OAuth metadata and dynamically registers one client for the installation with scope `mcp`.
4. Speakeasy retains and reuses that client. An existing Clay credential or registered client must be reused when reconnecting rather than triggering another registration.
5. Each person signs in with their own Clay account and authorizes access. The authorizing person must be a member of the Clay workspace.

Clay checks the **Unknown** policy on every token issuance. Turning it off blocks new authorizations and refresh-token exchanges for dynamically registered clients, including an existing Speakeasy installation. [Clay integration guide]

## Speakeasy path

- Use **From the catalog** when the paired Clay catalog entry is available. Until that entry is published, use **Hosted remotely** with the same fixed endpoint. Both routes use the standard Add flow; there is no guided setup wizard. When Guardrails is offered on the catalog path, the configuration button is **Continue**; select it, then select **Skip** on the Guardrails step. [Paired catalog entry; AICP dashboard source]
- Select **User Identity** because each person authorizes with their own Clay account. [Clay integration guide; Speakeasy doctrine]
- In **Settings > Sign-in > Credentials**, keep a matching Clay credential when it is already enabled. Reusing that credential also reuses its registered client and prevents another dynamic registration. Only use **Add credential** when no matching enabled credential exists. [Clay integration guide; AICP dashboard source]
- If registration returns `429`, wait for the duration in the `Retry-After` response before retrying. Do not repeatedly remove and recreate the credential. [Clay integration guide]
- If incomplete identity setup leaves the server disabled, recover it at **Settings > General > Availability**: select **Enabled**, select **Save**, then select **Continue** if the confirmation appears. [AICP dashboard source]

## Rendered-fact provenance

- `external.md` administrator policy, workspace membership, no upstream client creation, and the effect of disabling **Unknown**: Clay integration guide.
- `speakeasy.md` endpoint, automatic registration, credential reuse, per-IP registration limit, `Retry-After`, individual sign-in, and workspace membership: Clay integration guide and OAuth metadata.
- `speakeasy.md` catalog-first and hosted-remote fallback flows, Guardrails controls, enabled-credential reuse, and disabled-state recovery: paired catalog entry and AICP dashboard source.

## Open questions

None for first connection.

## Provenance

- `https://university.clay.com/docs/connect-to-clay-mcp` — observed `2026-12-12T01:47:56Z`; hosted MCP URL, open RFC 7591 registration without approval, `mcp` registration scope, registration rate limits and `Retry-After`, register-once credential reuse, Clay admin policy path and behavior, workspace membership, and individual authorization.
- `https://api.clay.com/v3/mcp` — observed `2026-12-12T01:47:56Z`; hosted Streamable HTTP MCP endpoint.
- `https://api.clay.com/.well-known/oauth-protected-resource/v3/mcp` — observed `2026-12-12T01:47:56Z`; resource identifier, authorization server, and supported `mcp` scope.
- `https://api.clay.com/.well-known/oauth-authorization-server` — observed `2026-12-12T01:47:56Z`; issuer, authorization endpoint, token endpoint, dynamic registration endpoint, and PKCE `S256` support.
- Paired Speakeasy Clay catalog entry — observed `2026-12-12T01:47:56Z`; catalog presence and catalog-first Add path.
- AICP dashboard source at `client/dashboard/src/pages/catalog/AddServerDialog.tsx`, `CatalogGuardrailsPhase.tsx`, and `client/dashboard/src/pages/mcp/x/tabs/settings/sections/VisibilitySection.tsx` — observed `2026-12-12T02:05:00Z`; catalog Guardrails controls and **Settings > General > Availability** recovery. `CredentialsSection.tsx` establishes matching enabled credential reuse under **Settings > Sign-in > Credentials**.
- `doctrine/speakeasy-setup.md` — observed `2026-12-12T01:47:56Z`; fixed setup anchors and identity mode.
