---
research_version: 1
slug: cloudflare
researched_at: "2026-12-16T23:42:10Z"
---

# Cloudflare — Research Dossier

## Source ruling

Cloudflare's official [Cloudflare's own MCP servers](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/) page is the primary setup source. It identifies the hosted Cloudflare API MCP endpoint, Streamable HTTP transport, and browser-based OAuth flow. Cloudflare's official [MCP repository](https://github.com/cloudflare/mcp) independently publishes the same endpoint and interactive sign-in behavior. Live endpoint and OAuth metadata observations establish the authentication details.

The published Speakeasy catalogue entry `com.cloudflare/mcp` establishes the catalogue identity and fixed endpoint `https://mcp.cloudflare.com/mcp`. `doctrine/speakeasy-setup.md` is the authority for Speakeasy-side labels and flow.

## Verified findings

### Hosted endpoint and transport

- Cloudflare publishes `https://mcp.cloudflare.com/mcp` as the Cloudflare API MCP server endpoint and says it is the single server for working with the Cloudflare API. [Provider documentation; provider repository]
- The endpoint uses Streamable HTTP at `/mcp`. [Provider documentation]
- An unauthenticated POST returned `401 Unauthorized` with a Bearer challenge pointing to `https://mcp.cloudflare.com/.well-known/oauth-protected-resource/mcp` and requesting `user:read account:read`. [Endpoint observation]
- The hosted server can read configurations, manage services, and perform authorized actions across a user's Cloudflare accounts. The permissions selected during authorization control what the connected agent may access. [Provider documentation]

### Account access and provider-side preparation

- Each person needs a Cloudflare account with access to the accounts and permissions they intend to authorize. [Provider documentation]
- No Cloudflare dashboard configuration or OAuth application registration is required before the interactive OAuth connection. Cloudflare says connecting redirects the person to Cloudflare to authorize with OAuth and select the permissions granted to the agent. [Provider documentation; provider repository]
- Cloudflare also documents an API-token path for CI/CD or automation, with tokens created at `https://dash.cloudflare.com/profile/api-tokens`. That current dashboard path was confirmed from the provider page but is not needed for this guide's recommended per-user OAuth path. [Provider documentation; provider repository]
- Sign-in and consent happen during first use after the server identity is configured. The public sources do not enumerate the exact labels on the authenticated Cloudflare sign-in, account-selection, or permission-selection screens. The setup guide therefore describes the operation without inventing console labels. [Provider documentation; provider repository]

### OAuth discovery and automatic registration

- Protected-resource metadata names `https://mcp.cloudflare.com` as the authorization server and advertises `user:read` and `account:read` as the resource scopes. [Protected-resource metadata]
- Authorization-server metadata publishes `https://mcp.cloudflare.com/authorize`, `https://mcp.cloudflare.com/token`, and `https://mcp.cloudflare.com/register`. It supports authorization code and refresh token grants and requires PKCE `S256`. [Authorization-server metadata]
- The authorization server advertises both Client ID Metadata Documents (CIMD) and a Dynamic Client Registration endpoint. Speakeasy prefers CIMD when both are available, while a matching DCR credential also works. [Authorization-server metadata; repository probe; GRW-644 review]
- Registration choice: **Client ID Metadata Document (CIMD)** by default, with **Dynamic Client Registration (DCR)** also valid. Speakeasy configures the client automatically; the operator does not supply a client ID or secret. Neither registration path was completed during research. [Authorization-server metadata; Speakeasy doctrine; GRW-644 review]

### Speakeasy path

The selected path follows the current `doctrine/speakeasy-setup.md` skeleton:

#### Add the server in Speakeasy {#add-server-in-speakeasy}

1. Open **MCP Gateway > MCP**, select **Add new**, and choose **From the catalog**.
2. Search for **Cloudflare**, open the entry for `https://mcp.cloudflare.com/mcp`, and select **Add**.
3. If an endpoint chooser appears, keep the documented hosted endpoint, then continue.
4. Keep **User identity** selected and add the server to the project. If the button says **Continue**, continue and then choose **Skip** on **Guardrails**.
5. If the server is added but disabled because identity setup did not finish, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project**, open **View server**.

The fixed hosted endpoint uses the catalogue path. **User identity** is required because each person signs in with their own Cloudflare account and chooses the permissions to grant. [Provider documentation; Speakeasy doctrine]

#### Connect your credentials {#connect-speakeasy-credentials}

Automatic setup discovers authorization server `https://mcp.cloudflare.com`, defaults to **Client ID Metadata Document (CIMD)**, and requests resource scopes `user:read account:read`; there is no client ID or secret to enter. A matching **Dynamic Client Registration (DCR)** credential is also valid. Recovery accepts either method for the issuer so it does not create a duplicate credential. Turning on or adding a credential requires Speakeasy organization administrator access; project write access is enough to add the server but does not expose those credential controls. A new credential uses **Each person's own account**, **Client ID Metadata Document (CIMD)**, the documented issuer, and scopes `user:read account:read`. If the completed server remains disabled, use **Settings > General > Availability**, choose **Enabled**, save, and continue if prompted. [Protected-resource metadata; authorization-server metadata; Speakeasy doctrine; GRW-644 review]

The first time each person uses the server, Cloudflare redirects them to sign in and select the permissions to grant to the agent. The exact authenticated Cloudflare screen labels are unpublished, so the guide uses a resilient operation-level instruction. [Provider documentation; provider repository]

The closing pointer sends readers to [Cloudflare's own MCP servers](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/) for tool behavior, API-token use, and protocol details beyond setup. [Provider documentation; Speakeasy doctrine]

## Rendered-fact provenance

- `external.md` account requirement, lack of provider-side setup, and first-use sign-in: provider documentation and provider repository.
- `speakeasy.md` endpoint, issuer, scopes, dynamic registration, and individual sign-in behavior: provider documentation plus endpoint observations.
- `speakeasy.md` catalogue path: guide-level `speakeasy_add_server: catalog` for the fixed endpoint.
- `speakeasy.md` navigation, identity labels, automatic configuration, and disabled-state recovery: `doctrine/speakeasy-setup.md`.

## Sources

1. **Speakeasy catalogue entry:** `com.cloudflare/mcp`, observed 2026-12-16.
2. **Provider documentation:** [Cloudflare's own MCP servers](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/), observed 2026-12-16.
3. **Provider repository:** [Cloudflare MCP Server](https://github.com/cloudflare/mcp), observed 2026-12-16.
4. **MCP endpoint:** `https://mcp.cloudflare.com/mcp`, observed 2026-12-16.
5. **Protected-resource metadata:** `https://mcp.cloudflare.com/.well-known/oauth-protected-resource/mcp`, observed 2026-12-16.
6. **Authorization-server metadata:** `https://mcp.cloudflare.com/.well-known/oauth-authorization-server`, observed 2026-12-16.
7. **Speakeasy doctrine:** `doctrine/speakeasy-setup.md`, read 2026-12-16.
8. **Speakeasy OAuth doctrine:** `doctrine/ai-control-plane-oauth.md`, read 2026-12-16.
9. **Review evidence:** GRW-644 review, received 2026-12-17.

## Research limitations and unverified claims

- No authenticated Cloudflare account was used, so the browser sign-in, account-selection, permission-selection, and authenticated tool flow were not exercised.
- The guide was not walked through in a live Speakeasy environment.
- OAuth registration support is based on live discovery metadata and Speakeasy doctrine. No registration request was submitted and no authenticated connection was completed.
- Both CIMD and DCR are advertised, but neither registration method was verified with an authenticated Speakeasy connection. The guide uses Speakeasy's preferred CIMD default and accepts an existing DCR credential.
