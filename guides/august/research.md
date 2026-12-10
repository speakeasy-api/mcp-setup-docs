---
research_version: 1
slug: august
researched_at: "2026-12-10T00:22:05Z"
---

# August — Research Dossier

## Source ruling

August's official [How to install our MCP](https://www.getaugust.ai/blog/install-mcp) article is the primary setup source. It publishes the hosted endpoint, requires an August account, says that a person signs in on first connection, and gives manual setup paths for several MCP clients. Live observations of the MCP and OAuth discovery endpoints establish the authentication details that the article does not enumerate.

The Speakeasy catalogue entry `ai.getaugust/mcp` establishes catalogue identity. `doctrine/speakeasy-setup.md` is the authority for Speakeasy-side labels and flow.

## Verified findings

### Hosted endpoint and transport

- The official article publishes `https://mcp.getaugust.ai/mcp` as the single MCP URL. [Provider article]
- An unauthenticated request to that URL returned `401 Unauthorized` with a Bearer challenge pointing to `https://mcp.getaugust.ai/.well-known/oauth-protected-resource/mcp`. The catalogue declares the endpoint as Streamable HTTP. [Endpoint observation; catalogue]

### Account and provider-side preparation

- Each person needs an August account. The provider says to create one at `https://app.getaugust.ai` before connecting if necessary. [Provider article]
- The provider says the first connection prompts the person to sign in with their August account. It does not instruct an administrator to create an OAuth application, copy credentials, or configure a redirect URI. [Provider article]
- Access to Digital Twins is represented as an account requirement rather than a setup procedure. The public setup article does not document role, workspace, or plan-specific access rules. [Provider article; Research limitation]

### OAuth discovery and automatic registration

- Protected-resource metadata names `https://login.getaugust.ai` as the authorization server and supports bearer tokens in the request header. [Protected-resource metadata]
- Authorization-server metadata at `https://login.getaugust.ai/.well-known/oauth-authorization-server` publishes authorization, token, registration, revocation, and JWKS endpoints; supports authorization code and refresh token grants; requires PKCE `S256`; and advertises `client_id_metadata_document_supported: true`. [Authorization-server metadata]
- Registration choice: **Auto-Configure**. The metadata advertises both CIMD and DCR, so Speakeasy defaults to CIMD; neither method is singled out because no failure is known. No client ID or secret is required from the operator. [Authorization-server metadata; Speakeasy doctrine]

### Speakeasy path

- The native catalogue includes the published `ai.getaugust/mcp` entry with the same hosted endpoint. Because catalogue availability can depend on the organization's source, the guide uses the catalogue when listed and otherwise gives the custom-remote path. [Catalogue; Speakeasy doctrine]
- The identity mode is **User Identity** because each person signs in to their own August account. The provider and client are discovered automatically. [Provider article; endpoint observations; Speakeasy doctrine]
- A server left disabled after incomplete identity setup is enabled through **Settings > Danger Zone > Server Availability**. [Speakeasy doctrine]

## Rendered-fact provenance

- `external.md` account requirement and first-use sign-in: provider article.
- `speakeasy.md` endpoint, sign-in behavior, and lack of manually supplied credentials: provider article plus endpoint observations.
- `speakeasy.md` catalogue identity: Speakeasy native catalogue entry `ai.getaugust/mcp`.
- `speakeasy.md` navigation, identity labels, automatic configuration, disabled-state recovery, and fallback path: `doctrine/speakeasy-setup.md`.

## Sources

1. **Provider article:** [How to install our MCP](https://www.getaugust.ai/blog/install-mcp), observed 2026-12-10.
2. **MCP endpoint:** `https://mcp.getaugust.ai/mcp`, observed 2026-12-10.
3. **Protected-resource metadata:** `https://mcp.getaugust.ai/.well-known/oauth-protected-resource/mcp`, observed 2026-12-10.
4. **Authorization-server metadata:** `https://login.getaugust.ai/.well-known/oauth-authorization-server`, observed 2026-12-10.
5. **Catalogue:** `ai.getaugust/mcp`, version `1.0.0`, read from the Speakeasy code-driven catalogue on 2026-12-10.
6. **Speakeasy doctrine:** `doctrine/speakeasy-setup.md`, read 2026-12-10.

## Research limitations and unverified claims

- No authenticated August account was available, so the sign-in and consent screens were not exercised.
- The guide was not walked through in a live Speakeasy environment.
- August's public setup article does not specify roles, plans, workspace controls, Digital Twin sharing rules, or the exact consent-screen labels. The guide makes no claims about them.
- The OAuth registration choice is based on the live discovery metadata and Speakeasy doctrine; no registration request was submitted and no authenticated connection was completed.
