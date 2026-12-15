---
research_version: 1
slug: fly
researched_at: "2026-12-15T03:24:12Z"
---

# Fly.io — Research Dossier

Source ruling for this guide: Fly.io's hosted Fly MCP guide and Fly agent setup documentation are the primary setup sources. Live protected-resource and authorization-server metadata establish OAuth discovery and Dynamic Client Registration (DCR). The paired catalogue work keeps the promoted entry's existing identity, `io.fly.mcp/fly`, and its `https://mcp.fly.io` remote; the official endpoint therefore matches the promoted remote and does not require a new version.

## Server facts

- **Remote URL:** `https://mcp.fly.io`.
- **Transport:** Streamable HTTP. Fly's guide tells clients to add this URL as a remote HTTP or Streamable HTTP server.
- **Authentication:** Browser OAuth. No API token, client ID, or client secret is pasted during setup.
- **OAuth discovery:** `https://mcp.fly.io/.well-known/oauth-protected-resource` names `https://fly.io/mcp/oauth` as its authorization server and requires header bearer tokens. RFC 8414 path-inserted metadata at `https://fly.io/.well-known/oauth-authorization-server/mcp/oauth` advertises authorization-code and refresh-token grants, S256 PKCE, a DCR registration endpoint, and public-client token authentication. The platform discovery command completed with `authSetup=dcr`, `supportsDcr=true`, and no CIMD support.
- **Catalogue identity:** `io.fly.mcp/fly`, version `1.0.0`. The paired code entry uses the existing production overlay's name and remote.

## Authentication and access model

- Each person signs in through `fly.io` on first use and selects the intended organization.
- The consent screen controls access to organizations, existing Fly apps, Sprites, products, and operations. The server's unauthenticated OAuth challenge requests every advertised scope by default, including destructive or sensitive scopes such as `fly:apps:delete`, `fly:secrets:delete`, and `fly:machines:exec`. Users should remove permissions they do not need before approving the grant.
- A user needs a Fly.io account with membership in the intended organization and access to the apps or Sprites they will authorize. Their current Fly.io role and the OAuth grant continue to bound access; selecting an organization does not elevate the user's existing permissions.
- Organization SSO may require the usual browser verification.
- No vendor-side OAuth application registration is required because the server supports DCR.
- The server can expose both read and write tools. Client tool approvals are an additional control and do not enlarge the OAuth grant.

## First sign-in

After the catalogue server and its DCR credential are configured, the user opens the server's Inspect view and connects their account. The browser flow signs in to Fly.io, asks the user to choose an organization, and shows the resources and permissions being authorized. The user reviews and approves the smallest suitable grant, then returns to Speakeasy.

## Read-only verification

Fly's guide publishes this read-only first prompt: "List the Sprites I can access and show the organization name. Do not create, change, or delete anything." In Speakeasy's Inspect view, the equivalent direct tool check is to execute `list_sprites`. The tool lists Sprites visible to the current grant. A successful result verifies authenticated access without creating, changing, waking, or deleting a Sprite. The organization should be checked against the intended selection. If no Sprites are in the grant, `get_fly_context` is the documented read-only fallback for inspecting authorized bindings and restrictions.

## Guide plan

- `external.md` states the account, organization membership, resource access, SSO, and least-privilege prerequisites. There is no provider-side application or token setup.
- `speakeasy.md` uses the fixed catalogue endpoint, User Identity, automatic DCR, per-user first sign-in, organization selection, least-privilege consent, and read-only `list_sprites` verification.
- No guided setup wizard is needed: the endpoint is fixed and self-registering, and the generic catalogue/DCR flow leaves no vendor-side configuration step.

## Research limitations

- Fly's public guide does not prescribe one universal organization role. The guide therefore requires existing membership and access to the intended resources rather than inventing an owner or administrator requirement.
- Consent labels can vary with the products and resources selected. The guide describes the documented choices without claiming a fixed scope set.
- No authenticated tool call was made during research, and no customer or organization details were used.

## Provenance

- `https://mcp.fly.io/guide.md` (Fly MCP guide) — observed `2026-12-15T03:24:12Z`. Backs the endpoint, browser OAuth, organization and resource selection, least-privilege guidance, first sign-in, read-only first prompt, and tool behavior.
- `https://docs.fly.io/model-context-protocol/setup-agent` (Fly agent setup) — observed `2026-12-15T03:24:12Z`. Backs the fixed endpoint, browser OAuth, per-organization/app/product access, and absence of stored API tokens or client credentials.
- `https://mcp.fly.io/.well-known/oauth-protected-resource` — observed `2026-12-15T03:24:12Z`. Backs the protected resource, authorization server, bearer method, and advertised scopes.
- `https://fly.io/.well-known/oauth-authorization-server/mcp/oauth` — observed `2026-12-15T03:24:12Z`. Backs the issuer, authorization and token endpoints, DCR registration endpoint, grants, S256 PKCE, and public-client authentication.
- `GRW-612` — assignment source observed `2026-12-15T03:24:12Z`. Establishes ownership of the existing promoted catalogue identity and the `fly` guide; no private or customer details are reproduced.
- `doctrine/speakeasy-setup.md` — observed `2026-12-15T03:24:12Z`. Backs the Speakeasy setup flow and fixed anchors.

## Operator decisions

None.
