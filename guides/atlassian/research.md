---
research_version: 1
slug: atlassian
researched_at: "2026-12-14T02:53:01Z"
---

# Atlassian — Research Dossier

Source ruling for this Guide: the Atlassian Support collection for the
Atlassian MCP server (now under `support.atlassian.com/atlassian-ai-gateway/`;
the old `atlassian-rovo-mcp-server` paths redirect there) is the primary setup
source. Its current getting started page specifies the v2 endpoint
`https://mcp.atlassian.com/v2/mcp` and the March 1, 2027 transition for
existing v1 use. The security and access policies
collection supplies organization-admin controls. Live endpoint and OAuth
metadata corroborate the endpoint and establish that the discovered issuer
supports Client ID Metadata Documents (CIMD) and Dynamic Client Registration
(DCR). The marketing site is corroborative only. Re-verified
`2026-12-14`.

## Server facts

- **Remote URL:** `https://mcp.atlassian.com/v2/mcp`. Atlassian's getting
  started page lists it under "Other MCP-compatible clients" and in every
  client example. The previous `https://mcp.atlassian.com/v1/mcp/authv2`
  endpoint is v1; Atlassian says: "On March 1, 2027 any existing utilization
  of v1 will automatically start to expose and utilize v2 tools. Any
  incompatible clients will need to clear cached clientIds or .well-known
  credentials to support continued authentication." The catalogue retains
  version 1.0.0, so existing Speakeasy installations are not changed
  automatically by this update. Because version 2.0.0 adds discovered sign-in
  metadata as well as a new URL, the Control Plane does not move v1 installs
  in place. An administrator should keep v1 running while adding and validating
  a new v2 installation, move clients and toolsets, and remove v1 only after
  the new connection works.
- **Gateway override (not rendered):** the same page says "If you're
  utilising an MCP gateway, you may want to expose all tools available in
  Atlassian MCP, rather than utilising the discovery and execute methods",
  using `https://mcp.atlassian.com/v2/mcp?tools=all`. Whether the Speakeasy
  AI Control Plane should use this override is an open question; the Guide
  renders the base URL. Because the base endpoint groups operations behind
  discovery and execute tools, an administrator must review toolsets and tool
  policies against the v2 tool list before cutover; a successful sign-in alone
  does not show that policies still restrict the intended individual actions.
- **Transport:** `streamable-http`. Atlassian's current examples configure the
  URL with HTTP transport. The older SSE endpoint
  `https://mcp.atlassian.com/v1/sse` is unsupported after June 30, 2026.
- **Authentication Option documented here:** OAuth 2.1 with automatic client
  registration. The issuer advertises both CIMD and DCR; Speakeasy detects the
  Atlassian sign-in settings when an administrator adds an **Each person's own
  account** credential. The metadata records the provider's dynamic-registration
  capability. OAuth is Atlassian's
  primary and recommended mechanism for an interactive user-driven connection.
  No Client ID or Client Secret is created in Atlassian Administration for this
  option.
- **OAuth discovery (probed 2026-12-14):** an unauthenticated JSON-RPC
  `initialize` POST to `https://mcp.atlassian.com/v2/mcp` returns HTTP 401
  with `WWW-Authenticate: Bearer
  resource_metadata="https://mcp.atlassian.com/.well-known/oauth-protected-resource/v2/mcp"`.
  That PRM names resource `https://mcp.atlassian.com/v2/mcp` and one
  authorization server, the path issuer
  `https://auth.atlassian.com/VCeDsk8ZHncYF1g234fKtc4lNipbBhu3`. Its
  `scopes_supported` lists 42 granular scopes (`read:me`, `read:account`,
  `offline_access`, `email`, and `*:agent-interface` / `*:twg` scopes across
  Jira, Confluence, Rovo, code, Goals, Projects, Bitbucket, Loom, Talent,
  Jira Align, Teams, artifacts, capacity planning, Focus, Assets, and Trello). The
  path issuer's metadata
  (`https://auth.atlassian.com/.well-known/oauth-authorization-server/VCeDsk8ZHncYF1g234fKtc4lNipbBhu3`)
  advertises `client_id_metadata_document_supported: true`, registration
  endpoint
  `https://auth.atlassian.com/VCeDsk8ZHncYF1g234fKtc4lNipbBhu3/dcr/register`,
  authorization endpoint `https://auth.atlassian.com/authorize`, token
  endpoint `https://auth.atlassian.com/oauth/token`, and token endpoint auth
  methods `none`, `client_secret_post`, `client_secret_basic`, and
  `private_key_jwt`. A prior `2026-09-30` anonymous DCR registration with the
  hosted callback as redirect URI returned HTTP 201 with a `client_id`; that
  write probe was not repeated during this revalidation. The base issuer
  `https://auth.atlassian.com` also advertises CIMD but no
  `registration_endpoint`; it is not the issuer the PRM names.
- **Access model:** after setup, each user signs in to Atlassian, selects the
  intended sites or workspaces, and enables the intended Atlassian apps. An
  organization setting can limit a new connection to one site and one Bitbucket
  and Trello workspace. Calls remain constrained by that user's product access
  and permissions.
- **Standing requirements:** an Atlassian Cloud site with Jira, Confluence,
  and/or Compass; the connecting user needs access to the intended Atlassian
  apps and a modern browser for OAuth. Atlassian documents no paid-plan gate
  for the MCP Server.
- **Organization controls that can block first connection:** OAuth client
  domains must be allowed in Atlassian MCP server settings; applicable
  organization IP allowlists also apply to MCP requests. Atlassian notes that
  app-management policy can also affect access but does not document a
  complete approval path on the MCP client page, so this Guide does not supply
  approval clicks. For strict egress filtering, direct the organization's
  network/security owner to allow `*.atlassian.net` for interactive widgets;
  this is not an Atlassian Administration change.
- **Alternative authentication not rendered by this Guide:** Atlassian also
  supports personal API tokens via Basic authentication and, where available,
  service-account API keys via Bearer authentication, but only when an
  organization admin enables **API token**. This is intended for non-interactive
  or machine-to-machine use and can expose fewer tools. It is excluded because
  the assigned interactive Speakeasy setup is directly supported by OAuth 2.1
  DCR and Atlassian recommends OAuth for that scenario.
- **Speakeasy MCP Catalog:** the paired `com.atlassian/mcp` update publishes
  version 2.0.0 with the verified v2 endpoint and discovered OAuth fields. It
  retains version 1.0.0 so existing installations keep their current version
  until an administrator chooses to upgrade.

## Credential flow

The selected Authentication Option does not require an Atlassian developer app
or pre-created credentials. The Speakeasy AI Control Plane follows the remote's
protected-resource metadata to the path issuer
`https://auth.atlassian.com/VCeDsk8ZHncYF1g234fKtc4lNipbBhu3`. When an
administrator adds an **Each person's own account** credential, Speakeasy uses
the detected sign-in settings and registers its own client. Do not construct or
substitute a registration endpoint, and do
not use the base issuer `https://auth.atlassian.com` in its place. The
registered client uses the hosted callback `{{ gram.oauth.callback_url }}`;
the reader does not create an OAuth app or paste the callback into an
Atlassian app registration.

At first use, the intended user completes Atlassian's browser authorization
flow, grants access to the relevant Atlassian Cloud site, and enables the
intended Atlassian apps. The user must already have product access and the
necessary permissions; OAuth does not expand them.

Before connecting, an organization admin must ensure that the hosted OAuth
callback is allowed if it is not already covered by the organization's
Atlassian-supported or custom domain rules. Atlassian's current published
supported-domain list does not name the Speakeasy AI Control Plane. Add the
exact hosted callback `{{ gram.oauth.callback_url }}` as a
custom domain pattern when required; it includes the protocol, valid host, and
callback path Atlassian's documented pattern rules accept.

## Console walkthrough

The only provider-side configuration is conditional organization governance.
If the Speakeasy redirect domain is already allowed and no relevant IP or app
policy blocks access, no provider console change is needed before adding the
server. Otherwise, follow the administration step below. The documented route
starts at [Atlassian Administration](https://admin.atlassian.com/); select the
organization if the account has more than one, then select **Connectors** >
**Atlassian MCP server**.

### Allow the Speakeasy OAuth domain {#allow-speakeasy-domain}

- Open `https://admin.atlassian.com/` and select the organization if more than
  one is shown.
- Select **Connectors**, then **Atlassian MCP server**.
- Check whether the allowed domain rules already cover the hosted callback. If
  they do not, select **Add domain** and add this exact custom domain pattern:
  `{{ gram.oauth.callback_url }}`. Atlassian requires a
  protocol and a valid host; this value also limits the rule to the callback
  path. The public provider docs do not name the input field or final
  save-button label; after entering the pattern, use the submission control
  shown in the console.
- Do not disable **Allow Atlassian supported domains** merely to add a custom
  domain. Atlassian documents that deselecting it blocks its supported-domain
  set.
- If the organization enforces Atlassian IP allowlists, ask the
  network/security owner to confirm that hosted Speakeasy requests comply with
  them. Atlassian says an MCP client's outbound addresses can matter, but no
  exact Speakeasy ranges are established by the public sources for this Guide.
- If strict egress filtering is enabled, ask the network/security owner to
  allow `*.atlassian.net` so interactive Jira and Confluence widgets can
  render. This change is made in the organization's network controls, not in
  Atlassian Administration.
- Value entered: the exact hosted OAuth callback above.
- Screenshot note: **Connectors** > **Atlassian MCP server** showing the domain list and
  **Add domain**, with organization-specific domains redacted.
- Recovery on first connection: if Atlassian denies the OAuth redirect, return
  to this page and verify the client origin matches an allowed domain or
  pattern. If authorization appears but tool calls return an IP permission
  error, update the relevant organization IP allowlist; the consent screen can
  still appear when subsequent tool calls are blocked.

If app-management policy blocks authorization, hand the failure to the site
admin who owns Marketplace and third-party app policy. Atlassian documents the
possible gate but not a complete approval path for this MCP client, so this
Guide does not prescribe clicks.

## Speakeasy setup

Canonical source: `doctrine/speakeasy-setup.md` (gram `main`
`68b3f78`), observed `2026-12-09`.

Per-guide values:

- Install path: the published **Atlassian** entry in the MCP Catalog; the
  paired catalogue PR makes version 2.0.0 the default
- Remote URL: `https://mcp.atlassian.com/v2/mcp` (shared public URL, not
  tenanted)
- `speakeasy_add_server`: `catalog`
- Authentication Option: OAuth, no provider credentials. Identity mode:
  **User Identity**
- Probe outcome: 401 with a `resource_metadata` challenge, so **Hosted
  remotely** preselects **User Identity** after **Verify connectivity**
- The PRM names a path issuer, reconfirmed on 2026-12-09 along with CIMD,
  DCR, and S256 support. The issuer recorded under Server facts is evidence
  from discovery, not a setup value. Use the provider discovered from the
  MCP URL; if there is ambiguity, match the full issuer from the live PRM,
  not just the hostname.
- CIMD / DCR: the path issuer advertises both; anonymous DCR returned 201.
  CIMD was not exercised end to end, so no registration method is named
- Credential recovery: first check **Settings > Sign-in > Credentials** for an
  existing **Each person's own account** credential. If absent, use **Add
  credential** > **Each person's own account**, keep the detected Atlassian
  sign-in settings, and click **Add credential**
- Scope: none entered. The default detected-sign-in path needs no scope input;
  the PRM advertises 42 granular scopes and Atlassian's consent screen determines the
  granted apps
- External credential fields: none. External governance step when required:
  {#allow-speakeasy-domain}
- Server Availability: when creation leaves the server **Disabled**, use
  **Settings > General > Availability**, select **Enabled**, click **Save**, and
  confirm with **Continue**
- Further reading:
  `https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/`

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select
**MCP**, click **Add new**, and choose **From the catalog**. Find and open
**Atlassian**, then click **Add**. In **Add to Project**, select **User
identity** and click **Add to Project**. If a **Guardrails** step appears,
skip it or configure a guardrail before adding the server.

Speakeasy configures the Authorization Server and registers a client
automatically. When that cannot complete, the server is kept **Disabled**
and the result says to finish setup in **Settings > Sign-in > Credentials**.

Screenshot note: the **Atlassian** catalogue entry in **Add to Project**, with
**User identity** selected.

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings > Sign-in > Credentials** and check for an
existing **Each person's own account** credential. If none exists, click **Add
credential**, select **Each person's own account**, keep the Atlassian sign-in
settings discovered from the MCP URL, and click **Add credential**. There is no
**Client ID** or secret to paste. If discovery fails, check the v2 remote URL
and retry connectivity verification; if multiple Authorization Servers appear,
match the full issuer in the live protected-resource metadata. If the server is
**Disabled**, open **Settings > General > Availability**, select **Enabled**,
click **Save**, and confirm with **Continue**.

When first prompted for provider access, sign in with the intended Atlassian
account, authorize the intended Atlassian Cloud site, and enable the intended
Atlassian apps. If the flow is rejected by organization policy, complete
{#allow-speakeasy-domain} and retry.

Screenshot note: **Settings > Sign-in > Credentials** showing an existing
**Each person's own account** credential, or **Add a credential** with **Each
person's own account** selected; values redacted.

### Upgrade an existing v1 installation {#upgrade-existing-v1-installation}

Version 1.0.0 remains available, so existing installations are unchanged until
an administrator acts. Version 2.0.0 changes both the URL and discovered
sign-in metadata, so the Control Plane directs tracked installations to
reinstall from the catalogue rather than offering an in-place upgrade. Keep v1
running while adding v2, validate sign-in and expected tools, and review
toolsets and tool policies against the v2 tool list. Atlassian's base v2
endpoint groups some operations behind discovery and execute tools, so confirm
that policies still restrict the intended actions before moving clients. Only
then remove v1. This preserves a working connection while creating fresh v2
OAuth state.

Closing pointer: "This guide covers setup only. For anything beyond it —
billing, tool behavior, limits — see Atlassian's MCP documentation at
https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/."

## Open questions

- Should the Speakeasy AI Control Plane use Atlassian's gateway override
  `https://mcp.atlassian.com/v2/mcp?tools=all` (flat tool list) instead of
  the base URL (discovery and execute tools)? Atlassian suggests it for MCP
  gateways; this is a product decision.
- Does CIMD registration against the path issuer complete end to end? Only
  DCR was exercised on `2026-09-30` (anonymous registration returned 201); the
  registration write probe was not repeated during this revalidation. If CIMD
  fails, the Guide should name **DCR** under **Advanced > Registration method**.
- When a base `https://auth.atlassian.com` provider already exists in the
  project, does the picker still offer the path issuer as **Will be
  created**? The rendered picker was not spot-checked.

## Provenance

Source inventory from the sweep:

- **Support and product/admin documentation — `support.atlassian.com`:** the
  primary MCP setup, authentication, troubleshooting, and organization-policy
  documentation. `/llms.txt` returned a 404 page, so the MCP collection's
  linked articles and targeted page fetches were used instead.
- **Developer documentation — `developer.atlassian.com`:** searched for a
  machine-readable index; `/llms.txt` returned 404. No separate current Rovo
  MCP setup flow was found or used.
- **Marketing/platform site — `atlassian.com`:** `/llms.txt` was available and
  identified the official remote MCP page; the page corroborates the product
  but does not add setup details.
- **Live service metadata — `mcp.atlassian.com` and `auth.atlassian.com`:** used
  to validate the endpoint, OAuth resource discovery, and CIMD/DCR support.
- **Repository observations:** the paired AICP catalogue update backs the
  catalogue publication state, version preservation, and the **Sign-in > Credentials** and **General
  > Availability** recovery paths. Speakeasy doctrine backs the hosted callback
  variable and the rest of the setup skeleton. Exact hosted outbound IP ranges
  remain unknown.

Sources drawn from:

- `speakeasy-api/aicp/server/internal/mcpregistry/catalogue/entries/com.atlassian/mcp/entry.json`,
  `versions/1.0.0.json`, and `versions/2.0.0.json` — observed `2026-12-14`.
  The paired update publishes v2 as the default while retaining v1 for existing
  installations. The prior Pulse mirror lookup is retired because the
  first-party entry itself was inspected.
- `speakeasy-api/aicp/client/dashboard/src/pages/mcp/x/tabs/settings/sections/authentication/CredentialsSection.tsx`
  and `AddCredentialSheet.tsx` — observed `2026-12-12`. Back checking existing
  credentials first and, when needed, **Add credential** > **Each person's own
  account**.
- `speakeasy-api/aicp/client/dashboard/src/pages/mcp/x/tabs/settings/sections/VisibilitySection.tsx`
  — observed `2026-12-12`. Backs **General > Availability** > **Enabled**,
  **Save**, and the **Continue** confirmation.

- `https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/`
  ("Get started with the Atlassian MCP server") — observed
  `2026-12-09`. Backs the v2 remote URL, the v1-to-v2 cutover on March 1, 2027, the MCP gateway `?tools=all` override, broad MCP-client support,
  OAuth 2.1 primary authentication, API-token availability, sign-in flow, and
  permissions warning.
- `https://support.atlassian.com/atlassian-ai-gateway/docs/set-up-clients/`
  ("Set up clients") — observed `2026-12-09`. Backs standing
  Cloud-site, product-access, browser, and OAuth requirements; API-token admin
  gate; and the legacy SSE retirement date.
- `https://support.atlassian.com/atlassian-ai-gateway/docs/authentication-and-authorization/`
  ("Authentication and authorization") — observed `2026-12-09`.
  Backs OAuth recommendation, interactive consent, API-token alternatives,
  header methods, and organization-admin enablement.
- `https://support.atlassian.com/atlassian-ai-gateway/docs/configure-oauth-2-1/`
  ("Configure OAuth 2.1") — observed `2026-12-09`. Backs OAuth
  bearer presentation, app/scope consent, site binding, permission enforcement,
  and first-connect OAuth recovery.
- `https://support.atlassian.com/atlassian-ai-gateway/docs/configure-authentication-via-api-token/`
  ("Configure authentication via API token") — observed
  `2026-12-09`. Backs excluded Basic/Bearer alternatives, their
  non-interactive purpose, admin gate, and reduced tool availability.
- `https://support.atlassian.com/atlassian-ai-gateway/docs/use-atlassian-rovo-mcp-server/`
  ("Use Atlassian Rovo MCP Server") — observed
  `2026-12-09`. Backs custom-client requirements, OAuth login, site
  authorization, app enablement, and the possible app-management-policy gate.
- `https://support.atlassian.com/security-and-access-policies/docs/control-atlassian-mcp-server-settings/`
  ("Control Atlassian MCP server settings") — observed
  `2026-12-09`. Backs **Connectors** > **Atlassian MCP server**, **Add domain**,
  **Allow Atlassian supported domains**, IP-allowlist behavior, `*.atlassian.net`
  egress, and the **API token** toggle.
- `https://support.atlassian.com/security-and-access-policies/docs/specify-ip-addresses-for-product-access/`
  ("Specify IP addresses for product access") — observed
  `2026-12-09`. Backs the Atlassian Administration URL, **Security** >
  **IP allowlists** route, **Create IP allowlist**, source-address/CIDR entry,
  and selection of the sites and apps to which an allowlist applies.
- `https://support.atlassian.com/security-and-access-policies/docs/available-atlassian-mcp-server-domains/`
  ("Available Atlassian MCP server domains") — observed
  `2026-12-09`. Backs the published default-domain list, domain-rule
  purpose, and protocol/host/pattern requirements; Speakeasy is not named.
- `https://support.atlassian.com/atlassian-ai-gateway/docs/troubleshoot-and-verify-your-setup/`
  ("Troubleshoot and verify your setup") — observed
  `2026-09-30`. Backs first-connect symptoms and recovery for access,
  scopes, redirects, browser pop-ups, and network filters.
- `https://www.atlassian.com/platform/remote-mcp-server` — observed
  `2026-09-30`. Corroborates that Atlassian operates the Rovo MCP
  Server for external AI clients.
- `https://mcp.atlassian.com/v2/mcp` — direct unauthenticated JSON-RPC
  `initialize` POST at `2026-12-14`. Returned HTTP 401 with a Bearer
  challenge naming the protected-resource metadata URL. (The v1
  `https://mcp.atlassian.com/v1/mcp/authv2` still returns 401 with its own
  PRM; not used.)
- `https://mcp.atlassian.com/.well-known/oauth-protected-resource/v2/mcp`
  — observed `2026-12-14`. Backs exact resource URL, the path authorization
  issuer, the 42 advertised granular scopes, bearer header method, and resource
  documentation URL.
- `https://auth.atlassian.com/.well-known/oauth-authorization-server/VCeDsk8ZHncYF1g234fKtc4lNipbBhu3`
  — observed `2026-12-14`. Backs the path issuer, CIMD support, the
  registration endpoint, authorization and token endpoints, and token
  endpoint auth methods. The earlier anonymous DCR result was not repeated.
- `https://auth.atlassian.com/.well-known/oauth-authorization-server` — observed
  `2026-12-09`. Backs the base issuer: CIMD advertised, no registration
  endpoint. Not the issuer the PRM names.
- `doctrine/speakeasy-setup.md` (`main` `0b2a462`) — observed `2026-12-12`.
  Backs the transcluded Speakeasy flow, fixed anchors, the catalogue flow, and
  closing-pointer form. Its credential and availability steps lag current
  AICP `main`, so the dashboard source above governs the recovery paths.
