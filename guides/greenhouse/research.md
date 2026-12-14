---
research_version: 1
slug: greenhouse
researched_at: "2026-12-14T00:00:00Z"
---

# Greenhouse — Research Dossier

## Source ruling

Greenhouse's support documentation controls eligibility, organization approval, redirect allowlisting, and scope management. Live Greenhouse-owned OAuth metadata controls discovery, registration, and client metadata support. The setup article is newer than the security FAQ and is controlling where they differ: Site Admins can add a custom client's redirect URL pattern in **Dev Center > MCP Access > Clients**; the older FAQ says to contact Greenhouse for a custom redirect URI.

No authenticated Greenhouse account was available. Authorization, organization approval, and the post-sign-in tool inventory were not tested. The public endpoint and OAuth discovery chain were tested without creating a client.

## Sources

- **Greenhouse MCP:** https://support.greenhouse.io/hc/en-us/articles/52090956642075-Greenhouse-MCP — endpoint compatibility, eligible tiers, Site Admin setup, organization-controlled scopes, and troubleshooting. Observed 2026-12-14.
- **Set up Greenhouse MCP with supported AI tools:** https://support.greenhouse.io/hc/en-us/articles/52096319906971-Set-up-Greenhouse-MCP-with-supported-AI-tools — fixed endpoint, Site Admin prerequisites, default read-only scopes, client approval, redirect URL patterns, authorization, and connection checks. Observed 2026-12-14.
- **Greenhouse MCP security FAQ:** https://support.greenhouse.io/hc/en-us/articles/57182931313819-Greenhouse-MCP-security-FAQ — OAuth Authorization Code with PKCE, Dynamic Client Registration, public clients without secrets, per-user authorization, and the older custom-client allowlist guidance. Observed 2026-12-14.
- **Protected-resource metadata:** https://mcp.greenhouse.io/.well-known/oauth-protected-resource/mcp — resource, authorization server, and `greenhouse:mcp_client` scope. Observed 2026-12-14.
- **Authorization-server metadata:** https://auth.greenhouse.io/.well-known/oauth-authorization-server — issuer, authorization and token endpoints, DCR endpoint, S256 PKCE, and CIMD support. Observed 2026-12-14.
- **MCP-host authorization metadata:** https://mcp.greenhouse.io/.well-known/oauth-authorization-server — MCP registration endpoint, `greenhouse:mcp_client` scope, and CIMD support. Observed 2026-12-14.
- **Speakeasy setup doctrine:** `doctrine/speakeasy-setup.md` — catalogue installation, callback rendering, and fixed Speakeasy anchors. Observed 2026-12-14.
- **Paired catalogue implementation:** `../aicp/server/internal/mcpregistry/catalogue/entries/com.greenhouse/mcp/` and `../aicp/client/dashboard/src/pages/catalog/provider-setup/` — catalogue entry and Greenhouse guided setup. Observed 2026-12-14.

## Server and OAuth facts

- Greenhouse documents the hosted Streamable HTTP endpoint as `https://mcp.greenhouse.io/mcp`. It is a shared fixed endpoint, not tenant-specific. [Greenhouse MCP setup article, observed 2026-12-14]
- An unauthenticated MCP request returned `401` with `WWW-Authenticate: Bearer resource_metadata="https://mcp.greenhouse.io/.well-known/oauth-protected-resource/mcp"`. The metadata names `https://auth.greenhouse.io` as the authorization server and `greenhouse:mcp_client` as the supported resource scope. [live metadata, observed 2026-12-14]
- The canonical authorization-server metadata advertises Authorization Code and refresh-token grants, S256 PKCE, `https://auth.greenhouse.io/register`, and `client_id_metadata_document_supported: true`. The MCP-host metadata advertises the same issuer with `https://mcp.greenhouse.io/oauth/register`, the MCP scope, and CIMD support. [live metadata, observed 2026-12-14]
- A registration POST with incomplete metadata reached both advertised registration endpoints and returned `invalid_client_metadata` requiring non-empty `redirect_uris`. No valid client was registered. Greenhouse's security FAQ independently documents DCR and says registered clients are public clients with `token_endpoint_auth_method: none` and no client secret. [live metadata and security FAQ, observed 2026-12-14]
- Greenhouse requires OAuth 2.0 with PKCE and Dynamic Client Registration for compatible clients. Speakeasy can register the client automatically; there is no client ID or secret for an administrator to copy. [Greenhouse MCP and security FAQ, observed 2026-12-14]

## Organization approval and access facts

- Greenhouse MCP is in open beta for Core, Plus, and Pro tiers. Legacy Essential, Advanced, and Expert tiers are not eligible. The setup article also requires browser redirects and popups to be allowed before setup begins. [Greenhouse MCP setup article, observed 2026-12-14]
- A Greenhouse Site Admin must add every connecting AI tool as a client before anyone in the organization can connect it. For an unlisted client, the Site Admin enters its name and redirect URL pattern under **Dev Center > MCP Access > Clients**. The description is optional. [Greenhouse MCP setup article, observed 2026-12-14]
- Site Admins control the available MCP scopes under **Dev Center > MCP Access**. If the organization has not configured MCP Access, Greenhouse applies default read-only scopes for listing applications, candidates, job interview stages, jobs, rejection reasons, scorecards, and users. Saving the page replaces those defaults; saving with no scopes removes access to all Greenhouse data. [Greenhouse MCP setup article, observed 2026-12-14]
- Each user authorizes with the email address tied to their own Greenhouse Recruiting account. Effective access is limited by the organization's enabled scopes, the user's existing permissions, and Greenhouse's supported capabilities. [Greenhouse MCP article, observed 2026-12-14]
- The newer setup article lets a Site Admin add a custom redirect URL pattern directly. The older security FAQ says custom clients must contact Greenhouse to add a redirect URI. The guide follows the newer, task-specific setup article and records the older statement here rather than presenting both as simultaneous requirements. [setup article updated 2026-12-09; security FAQ updated 2026-10-14; observed 2026-12-14]

## Setup facts and anchors

### Approve the Speakeasy client {#approve-speakeasy-client}

A Site Admin opens **Dev Center > MCP Access > Clients**, adds a client named for Speakeasy, enters `{{ gram.oauth.callback_url }}` as the redirect URL pattern, and saves it. This approval must precede sign-in.

### Review MCP scopes {#review-mcp-scopes}

The Site Admin reviews the scopes in **Dev Center > MCP Access**. Leaving the page unconfigured preserves Greenhouse's documented read-only defaults; saving makes the selected scopes the organization's ceiling.

### Guided setup {#guided-setup}

The catalogue wizard shows a generated **Redirect URL pattern**, links to Greenhouse's setup instructions, finishes automatic client setup or reuses a matching enabled credential, signs the current user in, and runs the connection test.

### Add the server in Speakeasy {#add-server-in-speakeasy}

Add Greenhouse from the MCP Catalog with **User identity**.

### Connect your credentials {#connect-speakeasy-credentials}

Use discovered DCR, enable the server if necessary, sign in, and run **Test connection**.

## Speakeasy setup

Render the canonical `doctrine/speakeasy-setup.md` catalogue path with these values:

- Add-server path: find **Greenhouse** in the MCP Catalog (`speakeasy_add_server: catalog`).
- Remote URL: `https://mcp.greenhouse.io/mcp` over Streamable HTTP.
- Identity mode: **User identity** with **Each person's own account**.
- OAuth probe: `401` with a protected-resource metadata challenge; issuer `https://auth.greenhouse.io`; DCR and CIMD are advertised. Greenhouse documents DCR for compatible clients, while the Control Plane's automatic setup may prefer CIMD when both are available.
- Client fields: no client ID or client secret is entered manually. Automatic setup creates or reuses a public PKCE client without a secret.
- Scope: `greenhouse:mcp_client` from protected-resource and MCP-host authorization metadata. Effective tool access is constrained by organization scopes and the user's permissions.
- Redirect approval: a Site Admin registers a pattern matching `{{ gram.oauth.callback_url }}` before sign-in.
- First-use behavior: each person signs in with the email address tied to their Greenhouse Recruiting account and authorizes the requested access.
- Connection check: **Test connection** initializes the MCP session and lists tools without invoking one.
- Further reading: https://support.greenhouse.io/hc/en-us/articles/52090956642075-Greenhouse-MCP.

Use the canonical catalogue installation, DCR recovery, availability, per-user sign-in, screenshot, and closing-pointer instructions with these values. The Greenhouse-specific guided setup precedes the manual path and covers Site Admin redirect approval and scope review.

## Connection check

The read-only connection check is Speakeasy's **Test connection** action. It initializes the MCP session and lists available tools without invoking a tool, so it verifies authorization and discovery without reading or changing Greenhouse recruiting records. The returned tool count depends on the organization's enabled scopes and the signed-in user's existing permissions.

## Open questions and limits

- No authenticated authorization was performed, so the exact consent-screen text and resulting tool count remain unverified.
- CIMD is advertised and a URL-shaped client ID is processed by the authorization endpoint, but Greenhouse's own setup documentation specifies PKCE plus DCR. The catalogue therefore prefers DCR while recording `supportsCimd: true` from live discovery.
- Greenhouse's Claude Code example currently uses `https://mcp.us.greenhouse.io/mcp`, while the same official article and the issue identify `https://mcp.greenhouse.io/mcp`. The fixed global endpoint is used because it is documented for remote clients and its live OAuth metadata resolves successfully. The regional-looking example is not added as a second remote without documentation defining its intended scope.
