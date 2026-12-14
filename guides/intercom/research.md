---
research_version: 1
slug: intercom
researched_at: 2026-12-14T05:40:50Z
---

# Intercom — Research Dossier

## Source ruling

Intercom's current MCP guide is authoritative for regional endpoints, authentication, Dynamic Client Registration (DCR), redirect allowlisting, and the browser authorization flow. Live OAuth discovery on both regional endpoints confirms that DCR is available. The previous guide's manually registered Developer Hub app is no longer the documented setup path.

The Intercom catalogue contains the fixed US endpoint. Because an administrator must choose the endpoint matching the workspace's data region, this guide retains the Custom remote flow for both US and EU workspaces.

## Server facts

- **Remote URLs:**
  - US: `https://mcp.intercom.com/mcp`
  - EU: `https://mcp.eu.intercom.com/mcp`
- **Workspace region:** `app.intercom.com` identifies a US-hosted workspace and `app.eu.intercom.com` identifies an EU-hosted workspace. Intercom does not offer its MCP server for Australian-hosted workspaces.
- **Transport:** Streamable HTTP. Intercom's older SSE endpoints are deprecated.
- **Authentication documented by this guide:** OAuth with DCR. Intercom recommends OAuth over a bearer token for normal client connections.
- **Authorization Servers:**
  - US issuer: `https://mcp.intercom.com`
  - EU issuer: `https://mcp.eu.intercom.com`
  - Each issuer advertises its own `/register`, `/authorize`, and `/token` endpoints.
- **OAuth probe:** an unauthenticated request to the US remote returns 401 with a `resource_metadata` challenge for `https://mcp.intercom.com/.well-known/oauth-protected-resource/mcp` and requests the `mcp operator` scopes. The protected-resource metadata names `https://mcp.intercom.com` as the Authorization Server. The EU endpoint follows the same regional pattern with its EU issuer.
- **Discovery result:** `mise run catalogue:discover https://mcp.intercom.com/mcp` exited successfully on 2026-12-14 and returned `authDiscoveryStatus: complete`, `authSetup: dcr`, and `supportsDcr: true`. Direct inspection of the EU Authorization Server metadata also found a registration endpoint.
- **Registration support:** Intercom advertises and documents DCR. Speakeasy requests an authorization-code Client with refresh tokens, response type `code`, and the canonical `{{ gram.oauth.callback_url }}` redirect URI. The Intercom Authorization Server supports public Clients (`none`), `client_secret_basic`, and `client_secret_post`, plus PKCE with `S256`. Intercom documents automatic registration, but successful registration with a Speakeasy callback after allowlisting has not been operator-verified in this research pass.
- **Scopes:** the protected-resource and Authorization Server metadata advertise `mcp` and `operator`. Speakeasy can use those advertised scopes without a manual scope override.
- **Redirect allowlist:** Intercom dynamically registers OAuth clients, but checks every registered redirect URI against an allowlist. `localhost` and `127.0.0.1` callbacks are allowed automatically. Other callbacks, including the Speakeasy callback, require an allowlist entry requested through Intercom Customer Support. One allowlist entry covers both regional MCP endpoints.
- **Support request inputs:** Intercom asks for the client's name and purpose, each complete redirect URI, its environment, the workspace ID, and any requested wildcard. The guide instructs administrators to request the exact Speakeasy callback URL.
- **Browser flow:** Intercom first shows an MCP consent page containing the client ID, requested permissions, and redirect address. After approval, Intercom shows its authorization screen and then returns the person to the client. Intercom advises checking that the redirect address belongs to the expected application.
- **Connection scope:** The authorization inherits the Intercom account's workspace access. The current MCP consent page summarizes access to conversations, contacts and companies, articles, Fin audiences, and Fin Operator. Fin Operator tools work only in workspaces that have that product.

## Reader setup

Before adding the server, the administrator needs:

1. An Intercom workspace hosted in the US or EU.
2. The workspace ID.
3. Access to Intercom Customer Support through Intercom's Messenger.
4. The Speakeasy OAuth callback URL, supplied by the guide template.
5. A person with access to the intended workspace who can complete browser authorization when first using the server.

No Intercom Developer Hub app, client ID, or client secret is required. DCR creates the OAuth Client automatically after Intercom has allowlisted the callback URL.

## Speakeasy setup

- **Remote URL:** use the US or EU URL selected above. Both are fixed shared endpoints, so `tenanted` is false; `speakeasy_add_server: custom-remote` selects the Custom remote path because the reader must choose between regions.
- **Authentication option:** per-user OAuth through DCR, mapped to **User identity**. No credential fields come from External setup. External setup produces the callback allowlist approval required before DCR.
- **OAuth evidence:** the remote returns a 401 resource-metadata challenge, the PRM names the matching regional issuer, and each issuer advertises a registration endpoint. DCR is advertised and provider-documented but not operator-verified for Speakeasy after callback allowlisting. Required Client inputs and exact scopes are recorded under Server facts.
- **Add path:** choose **Hosted remotely**, enter the regional URL, verify connectivity if prompted, select **User identity**, and save. Do not include catalog endpoint selection, Guardrails, or catalog completion controls.
- **Recovery:** open **Settings > Sign-in > Credentials**, keep or turn on a matching Intercom DCR credential, and add a credential only if none exists. Use **Each person's own account**, the matching regional Authorization Server, **New from scratch**, and **Dynamic Client Registration (DCR)**.
- **Availability:** after credentials are complete, enable the server under **Settings > General > Availability** if it remains disabled.
- **Further reading:** `https://developers.intercom.com/docs/guides/mcp`.

## Setup sequence

### Identify the workspace region {#identify-workspace-region}

Identify the workspace's region from its Intercom hostname and choose the matching MCP endpoint.

### Allow the Speakeasy callback {#allow-speakeasy-callback}

Ask Intercom Customer Support to allowlist the exact Speakeasy callback URL for the workspace. Then add the regional endpoint as a remote MCP server in Speakeasy with user identity. Speakeasy discovers the regional Authorization Server and registers a Client through DCR. Enable the server if Speakeasy kept it disabled while credentials were incomplete. On first use, sign in to Intercom, verify the redirect address on the consent page, and approve access.

## Failure modes

- **Invalid redirect URI / redirect URI is not in the allowlist:** confirm that Intercom has allowlisted the exact callback URL shown in the guide. A Developer Hub app review does not add an MCP callback to this allowlist.
- **Wrong-region sign-in or technical-difficulties page:** remove the connection and add it again using the endpoint matching the workspace's region.
- **Authorization could not be completed:** the consent page expires after 15 minutes and only one connection can be pending per browser. Start the connection again and finish only one browser flow.
- **Australian workspace:** stop; Intercom does not document an MCP endpoint for Australian-hosted workspaces.

## Open questions

None block first connection. Intercom does not publish an allowlist turnaround time.

## Provenance

- `https://developers.intercom.com/docs/guides/mcp` — observed `2026-12-14T05:40:50Z`. Backs regional endpoints, Australian exclusion, Streamable HTTP, OAuth recommendation, DCR, redirect allowlisting, required support-request details, consent behavior, and troubleshooting.
- `https://mcp.intercom.com/mcp` and `https://mcp.intercom.com/.well-known/oauth-protected-resource/mcp` — observed `2026-12-14T05:40:50Z`. Back the 401 challenge, regional issuer, and `mcp operator` scopes.
- `https://mcp.intercom.com/.well-known/oauth-authorization-server` — observed `2026-12-14T05:40:50Z`. Advertises the US issuer, `/register`, `/authorize`, and `/token` endpoints, supported token authentication methods, PKCE, and scopes.
- `https://mcp.eu.intercom.com/.well-known/oauth-authorization-server` — observed `2026-12-14T05:40:50Z`. Advertises the EU issuer and `/register`, `/authorize`, and `/token` endpoints.
- `mise run catalogue:discover https://mcp.intercom.com/mcp` — observed `2026-12-14T05:40:50Z`. Returned complete DCR discovery with `supportsDcr: true`.
- `https://www.intercom.com/help/en/articles/6124430-regional-data-hosting` — observed `2026-12-14T05:40:50Z`. Backs the workspace hostname and data-region mapping.
- `aicp/server/internal/remotesessions/proxyregister.go` at revision `4ed5fb19f65567d600a6f7d90d69ab88280e09f7` — observed `2026-12-14T05:40:50Z`. Backs the DCR Client fields and single canonical callback URL Speakeasy registers.
- `doctrine/speakeasy-setup.md` — observed `2026-12-14T05:40:50Z`. Backs the Custom remote setup structure and fixed anchors.
