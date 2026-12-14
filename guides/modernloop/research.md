---
research_version: 1
slug: modernloop
researched_at: "2026-12-14T02:48:45Z"
---

# ModernLoop — Research Dossier

Source ruling for this guide: ModernLoop's MCP setup and toolset documentation
are the primary sources for endpoint selection, transport, authentication,
tool capabilities, and consent. Live OAuth metadata corroborates each resource
and dynamic client registration. The paired catalogue PR establishes the
Control Plane labels and exposes both documented remotes.

## Server facts

- **Supported remote URLs:** `https://api.modernloop.io/mcp/readonly` and
  `https://api.modernloop.io/mcp`. Both use `streamable-http`.
- **Read-only choice:** the catalogue label is **Read-only**, described as
  "Read access to ModernLoop recruiting data." The `/mcp/readonly` endpoint
  exposes lookup and list tools only, requests read scopes only, and does not
  include create, update, or delete operations. ModernLoop recommends this
  endpoint unless the workflow needs to change ModernLoop data.
- **Write-capable choice:** the catalogue label is **Write-capable**, described
  as "Read and write access to ModernLoop recruiting data." The `/mcp`
  endpoint includes every read-only tool plus 15 write tools for candidates,
  applications, jobs, users, interview modules, organization settings, and
  scheduling tasks. Some tools delete interview-module data or cancel a
  scheduling task and are marked destructive by ModernLoop.
- **Endpoint selection:** recommend **Read-only**. Choose **Write-capable** only
  when users need write tools and the organization has approved read and write
  access. Install one endpoint for the intended access level rather than both.
- **Unsupported endpoint warning:** the catalogue setup supports exactly the
  two URLs above. Any other base URL is unsupported by this guide. ModernLoop
  documents `include_tools` and `exclude_tools` query parameters as optional
  filters on a supported endpoint, but the paired catalogue entry exposes the
  two unfiltered base URLs only.
- **Separate resources:** each endpoint is a separate OAuth resource. A token
  issued for one endpoint cannot call the other; changing the endpoint
  requires authorization for that endpoint.
- **Authorization boundary:** tool availability is the intersection of the
  endpoint, granted OAuth scopes, organization entitlements, and any connection
  filter. Existing ModernLoop account permissions still apply.
- **Safe connection check:** call `get_me`, or ask which ModernLoop user and
  organization are connected. ModernLoop documents that `get_me` inspects the
  current identity, granted scopes, and tool access. It is available on both
  endpoint choices and does not mutate recruiting data.

## Credential flow

- **Selected Authentication Option:** OAuth 2.1 authorization code with S256
  PKCE and dynamic client registration (DCR). No provider-side app
  registration, client ID, or client secret is required.
- **Discovery:** both endpoints return HTTP 401 with a Bearer challenge that
  points to endpoint-specific protected-resource metadata. Both metadata
  documents name `https://api.modernloop.io` as the authorization server.
- **DCR:** authorization-server metadata publishes
  `https://api.modernloop.io/oauth/register` as `registration_endpoint`,
  supports `authorization_code` and `refresh_token`, requires S256 PKCE, and
  lists token endpoint authentication method `none`. CIMD is not advertised.
- **Consent for Read-only:** users sign in and grant only the read scopes their
  workflow needs. The live resource metadata advertises 12 read scopes.
- **Consent for Write-capable:** users sign in and grant read and write scopes.
  In addition to the same 12 read scopes, live metadata advertises seven write
  scopes covering applications, candidates, users, interview modules, jobs,
  organization settings, and scheduling. Users should not approve this choice
  unless its write access is needed and approved.
- **Credential owner:** each user connects their own ModernLoop account. The
  account's existing permissions continue to limit available data and actions.

## Console walkthrough

No provider-side console setup is required. The OAuth client is registered
dynamically and each user signs in when first prompted.

## Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use the paired ModernLoop catalogue entry. In **Select endpoints to include**,
choose **Read-only** unless write tools are needed and approved; otherwise
choose **Write-capable**. Keep one endpoint selected. Continue with **User
Identity**. Stop if the catalogue presents any URL other than the exact two
supported remotes.

### Connect your credentials {#connect-speakeasy-credentials}

Confirm an **Each person's own account** credential exists. DCR should create
it automatically from ModernLoop's discovered authorization server; recovery
uses the detected ModernLoop server and dynamic registration. Each user signs
in and reviews scopes matching the selected endpoint. Validate either choice
without mutation by asking which ModernLoop user and organization are
connected, which uses `get_me`.

## Research limitations

- Public documentation does not state an MCP-specific plan requirement or the
  organization roles allowed to grant consent.
- The exact ModernLoop consent-screen controls are not documented, so the
  guide relies on the documented scope differences and on-screen prompts.

## Operator decisions

None. GRW-577 and the paired catalogue PR select both official base endpoints
and require a clear least-privilege choice between them.

## Provenance

- **ModernLoop MCP setup** — `https://docs.modernloop.io/mcp/setup`
  (observed 2026-12-14). Official source for both endpoints, Streamable HTTP,
  OAuth sign-in, PKCE, DCR, and the read-only recommendation.
- **ModernLoop MCP toolsets** — `https://docs.modernloop.io/mcp/toolsets`
  (observed 2026-12-14). Official source for separate OAuth resources, tool
  and scope differences, optional filters, and `get_me`.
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
- **Paired ModernLoop catalogue PR** —
  `https://github.com/speakeasy-api/aicp/pull/720` (observed 2026-12-14).
  Establishes catalogue identifier `io.modernloop/mcp`, both exact remotes,
  and the **Read-only** and **Write-capable** chooser labels.
- **Speakeasy setup canonical section** — `doctrine/speakeasy-setup.md`
  (observed 2026-12-14). Repository source for Control Plane navigation.
