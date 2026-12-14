---
research_version: 1
slug: modernloop
researched_at: "2026-12-14T02:48:45Z"
---

# ModernLoop — Research Dossier

Source ruling for this guide: ModernLoop's live API description and OAuth
metadata are the official public sources available for the hosted MCP server.
They establish the two endpoint variants, their requested scopes, OAuth
client registration, and a non-mutating identity operation. ModernLoop does
not publish a public MCP setup walkthrough, so the consent screen's exact
button labels and plan requirements remain unconfirmed.

## Server facts

- **Selected remote URL:** `https://api.modernloop.io/mcp/readonly`.
- **Selected transport:** `streamable-http`. An unauthenticated POST receives
  the MCP OAuth Bearer challenge rather than an SSE event stream.
- **Endpoint choice:** the selected `/mcp/readonly` endpoint advertises only
  the 12 read scopes `applications:read`, `activities:read`,
  `audit_logs:read`, `candidates:read`, `users:read`,
  `interview_modules:read`, `interviews:read`, `jobs:read`,
  `organization:read`, `schedules:read`, `tasks:read`, and
  `templates:read`. The separate `https://api.modernloop.io/mcp` endpoint
  advertises all 12 read scopes plus `applications:write`,
  `candidates:write`, `users:write`, `interview_modules:write`, `jobs:write`,
  `organization:write`, and `scheduling:write`.
- **Unsupported selection warning:** this guide and its paired catalog entry
  support only `/mcp/readonly`. Substituting `/mcp` is unsupported by this
  setup and would ask users to approve write-capable access. An organization
  that needs write tools must use a separately reviewed custom-server setup.
- **Authorization boundary:** the scope metadata describes the maximum access
  requested by each endpoint. The API description says identity and tool
  access are also determined by the acting user, granted scopes, endpoint
  variant, and connection-level tool filtering.
- **Safe connection check:** ask which ModernLoop user and organization are
  connected. ModernLoop's `GET /v1/me` operation returns the current identity,
  organization, granted scopes, and MCP tool access, accepts no parameters,
  and requires no scope. It does not mutate recruiting data.

## Credential flow

- **Selected Authentication Option:** OAuth 2.0 authorization code with PKCE
  and dynamic client registration (DCR). No provider-side app registration,
  client ID, or client secret is required.
- **Discovery:** both endpoints return HTTP 401 with a Bearer challenge that
  points to endpoint-specific protected-resource metadata. Both metadata
  documents name `https://api.modernloop.io` as the authorization server.
- **DCR:** authorization-server metadata publishes
  `https://api.modernloop.io/oauth/register` as `registration_endpoint`,
  supports `authorization_code` and `refresh_token`, requires S256 PKCE, and
  lists token endpoint authentication method `none`. CIMD support is not
  advertised.
- **Consent:** each user signs in to ModernLoop and reviews the access requested
  by the read-only scopes before approving the connection. The exact consent
  controls are not publicly documented, so the guide tells the reader to
  follow ModernLoop's on-screen prompts rather than inventing labels.
- **Credential owner:** each user connects their own ModernLoop account. The
  account's existing permissions continue to limit the data available.

## Console walkthrough

No provider-side console setup is required. The OAuth client is registered
dynamically and each user signs in when first prompted.

## Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use the paired ModernLoop catalog entry, keep **User Identity**, and add it to
the project. The catalog entry fixes the URL to the supported read-only
endpoint. Do not substitute the write-capable `/mcp` endpoint.

### Connect your credentials {#connect-speakeasy-credentials}

Confirm an **Each person's own account** credential exists. DCR should create
it automatically from ModernLoop's discovered authorization server; recovery
uses the detected ModernLoop server and dynamic registration. Each user signs
in and reviews the read-only access on first use. Validate without mutation by
asking which ModernLoop user and organization are connected.

## Research limitations

- No public ModernLoop MCP setup article was found. The live OAuth metadata
  establishes protocol behavior but not the consent page's exact labels.
- Public sources do not state an MCP-specific plan requirement or the
  organization roles allowed to grant consent.
- The paired catalog entry was not yet available in the local checkout, so
  its final catalogue identifier could not be cited. The requested fixed
  read-only endpoint is documented directly.

## Operator decisions

None. The issue selects the read-only endpoint and requires the write-capable
endpoint to be flagged as unsupported by this catalog setup.

## Provenance

- **ModernLoop Platform API OpenAPI description** —
  `https://api.modernloop.io/openapi.json` (observed 2026-12-14). Official
  API source for the current-identity operation and authorization boundary.
- **Read-only protected-resource metadata** —
  `https://api.modernloop.io/.well-known/oauth-protected-resource/mcp/readonly`
  (observed 2026-12-14). Official live source for the read-only resource and
  its 12 read scopes.
- **Write-capable protected-resource metadata** —
  `https://api.modernloop.io/.well-known/oauth-protected-resource/mcp`
  (observed 2026-12-14). Official live source for the base resource and its
  additional seven write scopes.
- **OAuth authorization-server metadata** —
  `https://api.modernloop.io/.well-known/oauth-authorization-server`
  (observed 2026-12-14). Official live source for endpoints, DCR, grants,
  PKCE, and client authentication.
- **Live MCP challenges** — `https://api.modernloop.io/mcp/readonly` and
  `https://api.modernloop.io/mcp` (observed 2026-12-14). Unauthenticated
  endpoint observations confirming endpoint-specific discovery.
- **Speakeasy setup canonical section** — `doctrine/speakeasy-setup.md`
  (observed 2026-12-14). Repository source for Control Plane navigation.
