---
research_version: 1
slug: kapa
researched_at: "2026-12-16T23:48:45Z"
---

# Kapa — Research Dossier

## Source ruling

Kapa's official [Platform MCP server reference](https://docs.kapa.ai/platform-mcp-server/reference) is the primary source for the shared endpoint and authentication flow. The [Platform MCP server overview](https://docs.kapa.ai/platform-mcp-server) establishes the server's purpose, permission model, and limitations. Live endpoint and OAuth metadata corroborate the endpoint and establish Dynamic Client Registration (DCR). The documentation and endpoint were observed on 2026-12-16.

This Guide is for Kapa's platform MCP server at `https://mcp.kapa.ai/mcp`, not the separate, project-specific hosted MCP servers that Kapa customers create to expose knowledge retrieval.

## Server facts

- **Remote URL:** `https://mcp.kapa.ai/mcp`. Kapa says every user connects to this same URL.
- **Transport:** `streamable-http`. The fixed Speakeasy catalogue entry declares this transport. The endpoint accepts MCP POST requests and rejects an unauthenticated initialization request with an OAuth challenge.
- **Purpose:** The platform MCP server lets an agent act on the connecting user's Kapa projects. It covers project setup and operation, including knowledge sources, integrations, customizations, and analytics. Account and team management, billing, single sign-on, and some source types remain in the Kapa dashboard. Analytics operations are read-only.
- **Authentication:** OAuth browser sign-in with a Kapa account. Kapa says the client first opens a consent page and then the Kapa login. The tools act as the signed-in user and reject calls for which that user lacks project permission. No Kapa API key or other Kapa credential is supplied to the MCP server.
- **Access requirement:** Each connecting person needs a Kapa account and the project permissions needed for the operations they ask the server to perform. Kapa documents that `list_projects` reports the person's permissions and that project operations are permission-checked.
- **Provider-side preparation:** No OAuth application, client ID, client secret, API key, callback URL, or provider-console setup is required before adding this shared server.
- **Catalogue:** The Speakeasy code-driven catalogue contains `ai.kapa/mcp`, version `1.0.0`, with the one remote `https://mcp.kapa.ai/mcp`, `streamable-http`, and DCR support. The Guide therefore uses the catalogue path and offers exactly that endpoint.

## Credential flow

1. An admin adds Kapa from the Speakeasy MCP Catalog and keeps **User identity** because every person authorizes their own Kapa account.
2. Speakeasy discovers the protected-resource metadata and authorization-server metadata from the endpoint.
3. The authorization server advertises DCR, so Speakeasy registers itself automatically. There is no client ID or secret to enter and no provider-side callback field.
4. On first use, each person completes Kapa's browser consent and login flow. The resulting tools act with that person's Kapa project permissions.

**OAuth discovery (probed 2026-12-16):** an unauthenticated MCP initialization POST returned HTTP 401 with `WWW-Authenticate: Bearer scope="openid", resource_metadata="https://mcp.kapa.ai/.well-known/oauth-protected-resource/mcp"`. The protected-resource metadata names resource `https://mcp.kapa.ai/mcp`, authorization server `https://mcp.kapa.ai/mcp`, scope `openid`, and bearer method `header`. Authorization-server metadata at `https://mcp.kapa.ai/.well-known/oauth-authorization-server/mcp` advertises issuer `https://mcp.kapa.ai/mcp`, authorization endpoint `https://mcp.kapa.ai/mcp/authorize`, token endpoint `https://mcp.kapa.ai/mcp/token`, registration endpoint `https://mcp.kapa.ai/mcp/register`, grants `authorization_code` and `refresh_token`, token endpoint authentication method `none`, and PKCE method `S256`. `client_id_metadata_document_supported` is absent, so CIMD is not supported; the registration endpoint establishes DCR.

## Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use the catalogue-only path selected by `speakeasy_add_server: catalog`: open **MCP** under **MCP Gateway**, select **Add new**, choose **From the catalog**, search for Kapa, and open the Kapa entry for `https://mcp.kapa.ai/mcp`. Keep that endpoint if an endpoint chooser appears. Keep **User identity**, add the server to the project, and skip **Guardrails** if that optional phase appears. If identity setup does not finish and the server remains disabled, use **Finish setup**; otherwise open **View server** after the success message. [Catalogue; Speakeasy doctrine]

### Connect your credentials {#connect-speakeasy-credentials}

Automatic setup should discover authorization server `https://mcp.kapa.ai/mcp` and **Dynamic Client Registration (DCR)**. No client ID or secret is entered. If recovery is needed, a Speakeasy organization administrator uses **Settings > Sign-in > Credentials**, matches the Kapa server, issuer, and DCR method, and keeps or enables the matching credential before continuing to the availability check. Project write access alone does not expose **Turn on** or **Add credential**. Only when there is no match, the organization administrator adds a new credential using **Each person's own account**, **New from scratch**, the discovered authorization server, and DCR. Leave **Scopes** empty so Speakeasy requests the issuer-advertised `openid` scope, then select **Add credential**. If the completed server remains disabled, use **Settings > General > Availability**, choose **Enabled**, save, and continue if prompted. [OAuth observations; Speakeasy doctrine; Speakeasy OAuth doctrine]

The first time each person uses the server, Kapa opens browser consent and login. The tools then act with that person's Kapa project permissions. [Provider reference]

## Rendered-fact provenance

- `external.md` account and permission requirements, lack of provider-side credential setup, and first-use browser sign-in: Kapa Platform MCP server reference and overview.
- `speakeasy.md` endpoint, per-user identity, DCR, issuer, scope, and lack of manually supplied OAuth credentials: Kapa documentation plus live endpoint observations.
- `speakeasy.md` catalogue identity and endpoint: Speakeasy catalogue entry `ai.kapa/mcp`.
- `speakeasy.md` navigation, identity labels, automatic setup, and disabled-state recovery: `doctrine/speakeasy-setup.md`, `doctrine/ai-control-plane-oauth.md`, and the organization-administrator permission clarification from maintainer review on PR #319.

## Sources

1. **Provider reference:** [Platform MCP server reference](https://docs.kapa.ai/platform-mcp-server/reference), observed 2026-12-16.
2. **Provider overview:** [Platform MCP server](https://docs.kapa.ai/platform-mcp-server), observed 2026-12-16.
3. **Provider permissions documentation:** [Role-based permissions](https://docs.kapa.ai/account/role-based-permissions), observed 2026-12-16.
4. **MCP endpoint:** `https://mcp.kapa.ai/mcp`, observed 2026-12-16.
5. **Protected-resource metadata:** `https://mcp.kapa.ai/.well-known/oauth-protected-resource/mcp`, observed 2026-12-16.
6. **Authorization-server metadata:** `https://mcp.kapa.ai/.well-known/oauth-authorization-server/mcp`, observed 2026-12-16.
7. **Catalogue:** entry `ai.kapa/mcp`, version `1.0.0`, read from the Speakeasy code-driven catalogue on 2026-12-16.
8. **Speakeasy doctrine:** `doctrine/speakeasy-setup.md`, read 2026-12-16.
9. **Speakeasy OAuth doctrine:** `doctrine/ai-control-plane-oauth.md`, read 2026-12-16.
10. **Speakeasy permission clarification:** maintainer review on PR #319 established that an organization administrator must turn on or add credentials; observed 2026-12-17.

## Research limitations and unverified claims

- No authenticated Kapa account was available, so the browser consent and login screens, authenticated tool list, and project permission enforcement were not exercised.
- The Guide was not walked through in a live Speakeasy environment.
- The OAuth registration choice is based on the required live probe, discovery metadata, the existing catalogue entry, and Speakeasy doctrine. No registration request was submitted and no authenticated connection was completed.
- The public documentation does not enumerate plans or licenses for the platform MCP server, so the Guide makes no plan or license claim.
