---
research_version: 1
slug: wiz
researched_at: "2026-12-15T03:05:49Z"
---

# Wiz — Research Dossier

## Source ruling

Wiz's official [Connect to the Remote Wiz MCP Server](https://docs.wiz.io/docs/connect-remote-wiz-mcp-server) page is the canonical setup source. It redirected to Wiz sign-in and could not be read without a Wiz account during this research. Wiz's public `wiz-sec-public/wiz-codex-plugin` repository links that page and supplies the public setup facts used here: the tenant feature gate, browser OAuth flow, default hosted endpoint, minimum `read:all` data permission, and instruction to leave optional data permissions unselected. Live protected-resource and authorization-server metadata establishes the endpoint's OAuth scopes and Dynamic Client Registration (DCR) behavior. The public AWS Tools for DevOps Agent Wiz connector corroborates the tenant feature gate and distinguishes browser sign-in from the optional Wiz MCP Integration service-account flow.

Observed `2026-12-15`.

## Server facts

- **Hosted remote:** `https://mcp.app.wiz.io`. The Speakeasy catalogue entry and Wiz's official Codex plugin use this shared commercial endpoint. It is not tenant-specific: at browser sign-in, the person connects to the Wiz tenant selected in their Wiz session. [Wiz Codex plugin README; catalogue entry]
- **Transport:** Streamable HTTP. The catalogue entry declares `streamable-http`, and an unauthenticated MCP `initialize` request reaches the endpoint and returns the expected OAuth challenge. [Catalogue entry; endpoint observation]
- **Other environments:** Wiz's official plugin says to follow the canonical Wiz page when connecting another Wiz environment. Because the catalogue entry is fixed to `https://mcp.app.wiz.io`, this Guide covers that commercial endpoint only and does not invent regional or tenant URLs. [Wiz Codex plugin README]
- **Tenant prerequisite:** A person who can change tenant AI settings must enable **Remote MCP Server** under **Settings > Tenant > AI Features** before anyone connects. Wiz's public material does not name the exact Wiz role required to change that setting. [Wiz Codex plugin README; AWS Wiz connector README]
- **Authentication Option documented here:** browser OAuth with DCR and **User identity**. Each person signs in to Wiz and the server acts with that person's Wiz role and Project access. No tenant-specific application, service account, client ID, or client secret is required for this option. [Wiz Codex plugin README; AWS Wiz connector README; authorization-server metadata]
- **Alternative not documented as the Speakeasy path:** Wiz also supports a Wiz MCP Integration (service account) using `Wiz-Client-Id`, `Wiz-Client-Secret`, and `Wiz-DataCenter` headers. Creating it requires permission to create integrations, and the integration can be scoped to Projects. Speakeasy can use the simpler DCR user flow, so this Guide does not ask an administrator to create those credentials. [AWS Wiz connector README and connector manifest]
- **Live OAuth discovery:** `POST https://mcp.app.wiz.io` returns HTTP 401 with `WWW-Authenticate: Bearer resource_metadata=https://mcp.app.wiz.io/.well-known/oauth-protected-resource`. Protected-resource metadata names resource `https://mcp.app.wiz.io/`, authorization server `https://mcp.app.wiz.io`, and scopes `read:all`, `create:penetration_test_findings`, and `offline_access`. Authorization-server metadata publishes `/oauth2/authorize`, `/oauth2/token`, and `/oauth2/register`; supports authorization code and refresh token grants with PKCE `S256`; permits unauthenticated registration; and does not advertise CIMD. The result is DCR. [Endpoint observations]
- **Minimum permission:** For read-only use, authorize `read:all`. If Wiz presents `offline_access`, keep it selected so Speakeasy can refresh the connection without requiring another sign-in. Do not select the optional `create:penetration_test_findings` data permission. Wiz states that with `read:all` as the only data permission, the server exposes no tools that can change Wiz. [Wiz Codex plugin README; endpoint metadata]

## Credential flow

### Enable the remote MCP server {#enable-remote-mcp-server}

1. A Wiz administrator, or another person allowed to change tenant AI settings, signs in to the Wiz portal.
2. They open **Settings > Tenant > AI Features**.
3. They enable **Remote MCP Server** for the tenant.
4. They give each person who will connect a Wiz account with the Wiz role and Project access appropriate for the data that person may read.

No client application is created and no callback URL is pasted for the DCR option. Speakeasy discovers the authorization server and registers the OAuth client automatically. [Wiz Codex plugin README; AWS Wiz connector README; endpoint metadata]

At first use, the person opens Wiz's browser sign-in, selects the intended tenant if prompted, authorizes `read:all`, keeps `offline_access` if Wiz presents it, and leaves `create:penetration_test_findings` unselected. The connection then acts as that person and is bounded by their Wiz role and Projects. [Wiz Codex plugin README; AWS Wiz connector README; endpoint metadata]

## Speakeasy setup

Canonical source: `doctrine/speakeasy-setup.md`, observed `2026-12-15`.

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use **From the catalog**, search for **Wiz**, and choose the entry whose endpoint is `https://mcp.app.wiz.io`. Keep **User identity** selected. Speakeasy discovers `https://mcp.app.wiz.io` as the authorization server and uses **Dynamic Client Registration (DCR)**. There is no client ID or client secret to paste.


### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy should configure **Each person's own account**, authorization server `https://mcp.app.wiz.io`, and **Dynamic Client Registration (DCR)**. If automatic setup does not finish, create or enable that credential under **Settings > Sign-in > Credentials**, then enable the server under **Settings > General > Availability** if needed.

The first browser authorization is per person. On Wiz's consent screen, authorize `read:all`, keep `offline_access` if it appears, and leave `create:penetration_test_findings` unselected. To verify the connection without changing Wiz, use a connected MCP client to ask Wiz to list issues visible to the signed-in person. A successful list confirms authentication and Project access; do not call a create or update tool. [Wiz Codex plugin README; endpoint metadata]

## Research limitations

- The canonical Wiz documentation page required Wiz sign-in during research. Its locator is preserved, but setup details were taken from Wiz's public official plugin repository and live metadata rather than from an authenticated tenant.
- Wiz's public material does not name the exact role needed to enable **Remote MCP Server**. The Guide therefore requires a person who can change tenant AI settings instead of inventing a role name.
- The catalogue endpoint is the shared commercial endpoint. Other Wiz environments are explicitly outside this Guide because the official public source points readers back to the authenticated canonical page instead of publishing stable alternate URLs.
- A live tenant authorization was not performed, so the exact consent-screen wording and a successful `list_issues` response were not observed. The official Wiz plugin establishes `read:all` as sufficient and read-only.

## Sources

- Wiz, [Connect to the Remote Wiz MCP Server](https://docs.wiz.io/docs/connect-remote-wiz-mcp-server), canonical provider documentation; sign-in required when observed `2026-12-15`.
- Wiz Security, [Wiz plugin for Codex](https://github.com/wiz-sec-public/wiz-codex-plugin), official public provider repository, observed `2026-12-15`.
- AWS, [Wiz connector setup](https://github.com/aws/tools-for-devops-agent/blob/main/connectors/wiz/README.md) and [connector manifest](https://github.com/aws/tools-for-devops-agent/blob/main/connectors/wiz/connector.yaml), public partner connector, observed `2026-12-15`.
- Live Wiz MCP endpoint and OAuth metadata: `https://mcp.app.wiz.io`, `https://mcp.app.wiz.io/.well-known/oauth-protected-resource`, and `https://mcp.app.wiz.io/.well-known/oauth-authorization-server`, observed `2026-12-15`.
- Speakeasy catalogue entry `io.wiz.app.mcp/wiz` version `1.0.0`, observed `2026-12-15`.
- `doctrine/speakeasy-setup.md`, observed `2026-12-15`.
