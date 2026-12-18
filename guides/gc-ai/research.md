---
research_version: 1
slug: gc-ai
researched_at: "2026-12-18T02:38:28Z"
---

# GC AI — Research Dossier

## Source ruling

GC AI's official [MCP connection guide](https://docs.gc.ai/api-reference/mcp/connecting) is the primary setup source. It publishes the hosted endpoint, OAuth sign-in behavior, organization-level prerequisite, connection paths, and a read-only verification. GC AI's official [MCP overview](https://gc.ai/mcp) corroborates the endpoint, account behavior, public-beta status, and admin enablement requirement. The official [MCP tools surface map](https://docs.gc.ai/api-reference/mcp/surface-map) classifies `get_projects` as read-only.

Live observations of the MCP endpoint and its public OAuth metadata establish the protected resource, exact issuer, registration endpoint, and confidential-client compatibility. The paired Speakeasy catalogue entry and setup wizard establish the catalogue identity and guided setup path. `doctrine/speakeasy-setup.md` is the authority for Speakeasy-side labels and flow.

## Verified findings

### Hosted endpoint and transport

- GC AI publishes `https://app.gc.ai/api/mcp` as its single hosted MCP endpoint for remote HTTP clients with OAuth. The paired catalogue entry declares Streamable HTTP. [MCP connection guide; paired catalogue entry]
- An unauthenticated MCP request returned `401 Unauthorized` and a Bearer challenge. Protected-resource metadata at `https://app.gc.ai/.well-known/oauth-protected-resource/api/mcp` names the same resource and one authorization server. [Endpoint observation; protected-resource metadata]

### Account, access, and provider-side preparation

- Each person signs in with their own GC AI account. Requests run as that person and expose only the GC AI data they can access. There is no API key for this MCP connection. [MCP overview; MCP connection guide]
- The organization must have the MCP server turned on. It is off by default, and a GC AI organization admin turns it on under **Settings > API**. Users may add the server and sign in before enablement; tools then ask them to contact an admin until the setting is turned on. The same connection begins working afterward without reconnecting. [MCP connection guide]
- GC AI describes the MCP server as public beta. This affects stability, not the first-connection steps. [MCP overview]

### OAuth discovery and confidential registration

- Protected-resource metadata advertises authorization server issuer `https://app.gc.ai/`. The trailing slash is part of the advertised issuer and must be preserved exactly. [Protected-resource metadata]
- Authorization-server metadata at `https://app.gc.ai/.well-known/oauth-authorization-server` repeats issuer `https://app.gc.ai/` and publishes authorization, token, registration, and JWKS endpoints. It supports authorization code and refresh token grants and requires PKCE `S256`. [Authorization-server metadata]
- The metadata advertises `client_secret_basic` and `client_secret_post` token endpoint authentication, as well as `none`. Speakeasy's confidential automatic-registration path requires `client_secret_basic`, so the advertised profile is compatible. [Authorization-server metadata; paired setup wizard]
- Registration choice: **Dynamic Client Registration (DCR)**. Public discovery completed successfully and the registration endpoint is advertised. No registration request was submitted, so this finding verifies the advertised contract rather than creating an ownerless client. No client ID or client secret belongs in the guide or catalogue entry. [OAuth discovery; authorization-server metadata]

### Provider preparation

#### Enable MCP in GC AI {#enable-mcp-in-gc-ai}

1. Sign in to GC AI as an organization admin.
2. Open **Settings** and select **API**.
3. Turn on the MCP server for the organization.

GC AI does not publish a more specific control label. Users can complete sign-in first, but tools do not run until an organization admin turns on MCP. [MCP connection guide]

### Speakeasy path

- `speakeasy_add_server: catalog` selects the paired **GC AI** catalogue entry at `https://app.gc.ai/api/mcp`. Use **User Identity** because each person signs in to their own GC AI account. [Paired catalogue entry; MCP connection guide]
- The paired guided setup wizard is recommended. It explains the admin prerequisite, reuses the automatically registered confidential DCR credential, opens GC AI sign-in, and runs Speakeasy's connection test. That test loads the server's tool list and reports the tool count without invoking a GC AI tool. [Paired guided setup wizard; Speakeasy setup doctrine]
- For manual setup, Speakeasy discovers exact issuer `https://app.gc.ai/` and uses **Dynamic Client Registration (DCR)**. There is no client ID, client secret, or OAuth scope to enter. [OAuth metadata; Speakeasy setup doctrine]
- GC AI recommends the read-only prompt “List my GC AI projects.” It calls `get_projects`, which the tools surface map classifies as read-only. Run it after GC AI MCP is enabled to confirm that the connection is scoped to the signed-in account. [MCP connection guide; tools surface map]

## Rendered-fact provenance

- `external.md` account requirement, admin prerequisite, Settings path, and no-credential statement: GC AI MCP connection guide and overview.
- `speakeasy.md` endpoint, individual sign-in, exact issuer, DCR behavior, and read-only project check: GC AI documentation plus live OAuth metadata.
- `speakeasy.md` catalogue identity and guided setup behavior: paired AICP catalogue entry and setup wizard.
- `speakeasy.md` navigation, identity labels, credential recovery, availability, and connection-test behavior: `doctrine/speakeasy-setup.md`.

## Sources

1. **Provider connection guide:** [Connecting](https://docs.gc.ai/api-reference/mcp/connecting), observed 2026-12-18.
2. **Provider overview:** [GC AI MCP](https://gc.ai/mcp), observed 2026-12-18.
3. **Provider tools map:** [MCP tools surface map](https://docs.gc.ai/api-reference/mcp/surface-map), observed 2026-12-18.
4. **MCP endpoint:** `https://app.gc.ai/api/mcp`, observed 2026-12-18.
5. **Protected-resource metadata:** `https://app.gc.ai/.well-known/oauth-protected-resource/api/mcp`, observed 2026-12-18.
6. **Authorization-server metadata:** `https://app.gc.ai/.well-known/oauth-authorization-server`, observed 2026-12-18.
7. **Paired catalogue entry and guided setup wizard:** AICP work for GRW-578, observed 2026-12-18.
8. **Speakeasy doctrine:** `doctrine/speakeasy-setup.md`, read 2026-12-18.

## Research limitations and unverified claims

- No authenticated GC AI account was available, so the admin setting, sign-in, consent, and read-only `get_projects` call were not exercised.
- No dynamic client registration request was submitted. Compatibility is based on the advertised registration endpoint and `client_secret_basic` support, in accordance with the repository's read-only discovery policy.
- The guide was not walked through in a live Speakeasy environment.
