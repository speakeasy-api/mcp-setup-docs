---
research_version: 1
slug: hubspot
researched_at: 2026-12-16T23:46:15Z
---

# HubSpot — Research Dossier

Authoritative source ruling for this guide: HubSpot now separates its
remote-server documentation into **Using the HubSpot MCP server**,
**Overview of the remote HubSpot MCP server**, and **Create a custom MCP
connector**. The custom-connector page is the source of truth for console UI
facts (navigation, button and field labels, and step order); the overview and
live OAuth metadata are the sources of truth for endpoint and authentication
facts. The current `developers.hubspot.com/ai-tools/mcp` landing page agrees
with those sources and no longer contains the stale pre-connector setup or
admin-connects-first claim recorded in the earlier research. The seven ticket
sources, the current setup pages, and the live OAuth metadata were rechecked
at `2026-12-16T23:46:15Z`. HubSpot's documented first-connection setup is
unchanged: create an MCP connector under **Development > MCP Connectors**,
copy its client ID and secret, and use OAuth with PKCE. The operator previously
confirmed that the Speakeasy MCP Catalog contains
`com.pulsemcp.mirror/hubspot`, titled **HubSpot**, so this Guide uses only the
catalog add-server path.

## Server facts

- **Remote URL**: `https://mcp.hubspot.com`. Setup page, Implementation
  overview: "Configuring your MCP client to connect to the HubSpot MCP
  server at `https://mcp.hubspot.com` using your app's OAuth
  credentials"; General connection instructions: "you can connect your
  MCP client to `https://mcp.hubspot.com` using your app's credentials."
  GA changelog: "Connect any MCP client that supports OAuth with PKCE to
  `https://mcp.hubspot.com` using your app's client ID and secret."
- **Transport**: `streamable-http`. Setup page's MCP Inspector
  walkthrough configures "**Transport Type:** Streamable HTTP" with
  "**URL:** `https://mcp.hubspot.com/`". Pulse mirror
  `com.pulsemcp.mirror/hubspot` v0.0.1 records remote type
  `streamable-http`. Corroborated by direct observation this run: an
  unauthenticated JSON-RPC POST to `https://mcp.hubspot.com` returns
  `HTTP 401` with `WWW-Authenticate: Bearer
  resource_metadata="https://mcp.hubspot.com/.well-known/oauth-protected-resource"`.
- **Authentication**: OAuth 2.1 authorization code with PKCE, required.
  Setup page: "you can use it with any MCP client that supports OAuth
  authentication with PKCE (Proof Key for Code Exchange). PKCE is
  required for authenticating with HubSpot's MCP server." GA changelog:
  "OAuth 2.1 with PKCE is required for all connections." The OAuth
  client (here, the Speakeasy AI Control Plane) presents the **Client
  ID** and **Client secret** of an **MCP connector** created in the
  HubSpot account (see credential flow). PKCE parameters per the setup
  page's troubleshooting section: "Generate a random `code_verifier`
  (43-128 characters)", "Derive the `code_challenge` from the verifier
  using the S256 method", "Include the `code_challenge` and
  `code_challenge_method=S256` in the authorization request. Include the
  `code_verifier` in the token exchange request."
  - Client registration is manual: the live authorization-server
    metadata (observed this run) advertises no `registration_endpoint`,
    and the Pulse mirror records dynamic client registration
    `supported: false`. This backs `client_registration: manual` in the
    Metadata; the MCP-auth-app flow below is the required path, so it is
    a server fact, not a gotcha.
  - Live authorization-server metadata
    (`https://mcp.hubspot.com/.well-known/oauth-authorization-server`,
    observed this run): issuer `https://mcp.hubspot.com`, authorization
    endpoint `https://mcp.hubspot.com/oauth/authorize/user`, token
    endpoint `https://mcp.hubspot.com/oauth/v3/token`, grant types
    `authorization_code` / `refresh_token` / `client_credentials`,
    `token_endpoint_auth_methods_supported: ["client_secret_post"]`,
    `code_challenge_methods_supported: ["S256"]`, introspection endpoint
    `https://mcp.hubspot.com/oauth/v3/token/introspect`.
  - Live protected-resource metadata (observed this run): resource
    `https://mcp.hubspot.com`, authorization server
    `https://mcp.hubspot.com`, `scopes_supported: []`,
    `resource_documentation: https://developers.hubspot.com/mcp`.
  - Token lifecycle (setup page, Troubleshooting): "OAuth access tokens
    expire after a set period"; clients refresh with the
    `refresh_token` from the initial flow; an expired/invalidated
    refresh token requires re-running the full OAuth flow. Handled by
    the connecting client, not a console step.
- **Scopes are automatic** (setup page, verbatim): "you don't explicitly
  define the connector's scopes. Instead, available scopes are automatically
  determined by two factors: The tools available in the MCP server at
  the time of installation. The permissions that the user chooses to
  grant during installation." There is no scope-selection field anywhere
  in the MCP connector UI (see {#scopes-are-automatic}).
- **Plan/licensing**: GA changelog, verbatim: "The remote HubSpot MCP
  server is graduating from beta and is now generally available to all
  HubSpot accounts." No plan-tier gate is documented anywhere for the
  remote server. The **MCP Auth Apps** UI itself was announced as public
  beta (changelog 2026-01-20; beta live 2026-01-13) and was still
  labeled "Public Beta" in the Spring 2026 Spotlight (2026-04-14). The
  current connector documentation carries no beta badge, so the Guide does
  not describe the connector UI as beta.
- **Permissions model** (setup page, verbatim): "All actions respect
  your existing HubSpot user permissions. Users can only view and modify
  records they have access to in HubSpot."
- **Sensitive data** (setup page warning, verbatim): "If your HubSpot
  account has Sensitive Data turned on, activity objects (such as calls,
  emails, meetings, notes, and tasks) will be blocked from access
  through the MCP server." The overview page adds: "The HubSpot MCP
  server doesn't allow access to custom Sensitive Data Properties,
  including Personal Health Information and other forms of Highly
  Sensitive Data." See {#sensitive-data-blocks-activities}.
- **Adjacent products, not this server** (recorded to prevent
  mis-navigation): the **developer MCP server** is a separate local tool
  — setup page note, verbatim: "The HubSpot MCP server documented on
  this page is separate from the developer MCP server. The developer MCP
  server helps developers build apps and CMS content assets locally on
  HubSpot's developer platform." (Its own GA changelog entry exists;
  different product.) The knowledge base's "HubSpot MCP Client" articles
  cover HubSpot's Breeze agents consuming *other* vendors' MCP servers —
  the reverse direction; also unrelated. The KB's "HubSpot connector for
  Claude" / "for ChatGPT" articles cover HubSpot-managed partner
  connectors, not the custom connector flow this guide documents. The Pulse
  mirror also records an npm package `@hubspot/mcp-server` (stdio, a
  `PRIVATE_APP_ACCESS_TOKEN` env var) — the legacy local server, not
  this remote server; not documented in this guide.

## Credential flow

Who acts: a user in the HubSpot account who can open the **Development**
workspace from the main navigation bar — that is where **MCP
Connectors** (formerly **MCP Auth Apps**) lives. The current setup page also links directly to
`https://app.hubspot.com/l/mcp-auth-apps/`. No HubSpot source names the exact
permission that gates this UI.
The KB's user-permissions guide documents a **Developer tools access**
permission (Account tab > Settings access) that lets users "access and
manage developer features, including: app management, developer
projects, development sandboxes, personal access keys for CLI
authentication, and developer test accounts" — a flagged inference that
this is the gate; MCP Auth Apps is not named there. That Account tab
sits within the screen for editing an individual user's permissions:
the same guide states, verbatim, "On the Account tab, you can set more
granular permissions for account administration," reached from the
settings icon in the top navigation bar via **Users & Teams**, then
selecting a user. The same guide's Super Admin requirement ("you must
be a Super Admin to access private apps") is scoped to *private apps*,
a different app type — not evidence about MCP auth apps (see open
questions).

What gets created: one **MCP connector** (formerly **MCP auth app**) in
the account's Development
workspace. HubSpot generates a **Client ID** and **Client secret** for
it; both stay viewable on the connector's details page (no one-time display).

Values the Speakeasy AI Control Plane needs, and where they come from:

| Value | Origin |
| --- | --- |
| Client ID | Generated by HubSpot; shown on the MCP connector's details page ({#copy-client-credentials}) |
| Client secret | Generated by HubSpot; shown on the same details page ({#copy-client-credentials}) |

Where `{{ gram.oauth.callback_url }}` gets pasted: into the **Redirect
URL** field of the **Create MCP connector** dialog
({#create-mcp-auth-app}). The setup page describes the field as "the URL
to use for OAuth authentication" and notes app details "you can update
later as needed" via **Edit info** on the details page. If multiple
redirect URLs are configured, "the first redirect URL will be used as
the default redirect" — keep the Speakeasy AI Control Plane callback URL
first (or the only entry). The page's
`http://localhost:6274/oauth/callback/debug` redirect applies only to
local testing with the MCP Inspector, not to this flow.

After setup, each end user connects through HubSpot's OAuth flow: select
the HubSpot account, grant the connector permissions based on the user's
HubSpot permissions, and authorize the connection.

## Console walkthrough

Primary source: the **Create a custom MCP connector** page
(developers.hubspot.com; fetched live this run). The flow is short: main
navigation > Development > MCP Connectors > Create MCP connector dialog >
Create > auto-redirect to the connector's details page. Every transition below
is documented except where flagged.

### Open MCP Connectors in the Development workspace {#open-mcp-auth-apps}

HubSpot renamed **MCP Auth Apps** to **MCP Connectors** (setup page
confirmed `2026-12-16T23:46:15Z`). The anchor keeps its original ID so existing links
stay valid.

- Entry: sign in at `app.hubspot.com`. Setup page, verbatim: "In the
  main navigation bar of your HubSpot account, navigate to
  **Development**." Then: "In the left sidebar menu, navigate to **MCP
  Connectors**."
- If navigation is unavailable, the setup page's direct account link is
  `https://app.hubspot.com/l/mcp-auth-apps/`; opening it still requires a
  signed-in account with access to this developer feature.
- Where **Development** sits within the main navigation bar (position,
  icon, whether behind a "More" overflow) is not documented; if the item
  is missing, the signed-in user likely lacks developer-tools access
  (flagged inference — see credential flow and open questions).
- Values entered: HubSpot sign-in only. Values copied: none.
- Screenshot note: the HubSpot main navigation bar with **Development**
  visible, and the resulting Development workspace with **MCP
  Connectors** highlighted in the left sidebar menu.

### Create the MCP connector {#create-mcp-auth-app}

- Setup page, verbatim: "In the upper right, click **Create MCP
  connector**."
- "In the dialog box, enter your connector details, which you can update
  later as needed" — fields, with the page's own descriptions:
  - **Name**: "the name of your connector" — a recognizable name such as
    `Speakeasy AI Control Plane`.
  - **Description**: "an optional description of your connector."
  - **Redirect URL**: "the URL to use for OAuth authentication" — paste
    `{{ gram.oauth.callback_url }}` here. Ignore the page's note about
    including `http://localhost:6274/oauth/callback/debug`; that
    redirect is only for local testing with the MCP Inspector.
  - **Icon**: "an optional icon for your connector."
- "Click **Create**."
- Multiple redirect URLs (setup page, verbatim): "If you're including
  multiple redirect URLs, the first redirect URL will be used as the
  default redirect." The dialog steps document a single **Redirect URL**
  field; how additional URLs are added is not documented (see open
  questions). Keep the Speakeasy AI Control Plane callback as the first
  (or only) entry.
- Values entered: **Name**, `{{ gram.oauth.callback_url }}` into
  **Redirect URL**, optional **Description**/**Icon**. Values copied:
  none yet.
- Screenshot note: the **MCP Connectors** page with the **Create MCP
  connector** button in the upper right and the creation dialog open,
  showing the **Name**, **Description**, **Redirect URL**, and **Icon**
  fields.
- Recovery: nothing bites — "you can update later as needed"; app
  details are editable afterward via **Edit info** on the details page
  ({#copy-client-credentials}).

### Copy the client credentials {#copy-client-credentials}

- Setup page, verbatim: "You'll then be redirected to the connector's
  details page, where you can view its client credentials, redirect URLs,
  and more. To edit your connector details, you can click **Edit info** in
  the upper right."
- Copy the **Client ID** and **Client secret** into the matching
  Speakeasy AI Control Plane fields; treat the Client secret like a
  password.
- Values copied: **Client ID** and **Client secret** → Speakeasy AI
  Control Plane credential fields.
- Screenshot exception: the credential values are plain text fields
  whose appearance adds nothing beyond the copied values.
- Recovery: none needed — the credentials remain viewable on the details
  page on later visits ("where you can view its client credentials"),
  so there is no one-time display to miss.

## Speakeasy setup

Canonical source: `doctrine/speakeasy-setup.md`, observed
`2026-12-16T23:46:15Z`.

Per-guide values:

- Remote URL: `https://mcp.hubspot.com` (shared, not tenanted)
- `speakeasy_add_server`: `catalog`; catalog presence resolved by the
  operator's Pulse lookup: `com.pulsemcp.mirror/hubspot`, title **HubSpot**
- Authentication Option: OAuth with a manually registered client; HubSpot
  requires PKCE. Identity mode: **User Identity**
- Probe outcome (`2026-12-16T23:46:15Z`): JSON-RPC `initialize` POST returns 401 with
  `WWW-Authenticate: Bearer
  resource_metadata="https://mcp.hubspot.com/.well-known/oauth-protected-resource"`
- PRM issuer: `https://mcp.hubspot.com`; PRM `scopes_supported: []`
- CIMD / DCR: neither. Authorization-server metadata has no
  `client_id_metadata_document_supported` and no `registration_endpoint`;
  token endpoint auth method `client_secret_post` only, so the client secret
  is required
- Catalog **Identity** default: the entry does not support client
  registration (Pulse records DCR unsupported), so **Add to Project**
  preselects **No Identity**; readers select **User Identity**. The server can
  remain **Disabled** until an organization admin adds the manual client under
  **Settings > Sign-in > Credentials**
- Credential type: **Each person's own account** > **New from scratch**
- Authorization server: `https://mcp.hubspot.com`
- Client ID and Client secret: generated in {#copy-client-credentials}; the
  secret is required because HubSpot supports `client_secret_post`
- Scopes: leave blank. HubSpot determines scopes automatically and the PRM
  advertises none, so blank requests nothing broader than the connector grants
- Redirect callback: `{{ gram.oauth.callback_url }}`, registered in HubSpot's
  **Redirect URL** field in {#create-mcp-auth-app} and confirmed against the
  **Redirect URI** displayed while adding the credential
- Availability: if the server remains **Disabled**, use **Settings > General >
  Availability**, choose **Enabled**, save, and continue if prompted
- Further reading:
  `https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server`

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select
**MCP**, then click **Add new** to open **Add MCP server**. Choose **From the
catalog**. On the **MCP Catalog** page, find **HubSpot** using **Search MCP
servers...**, open its catalog entry, and click **Add**. In **Add to
Project**, switch **Identity** from **No Identity** to **User Identity**,
then click **Add to Project** (click **Skip for now** if a **Guardrails**
step appears). If the server is added but kept disabled, click **Finish
setup**; otherwise, after **Added to your project** appears, click **View
server**. The server can remain **Disabled** until an organization admin adds
the manual client.

Screenshot note: the **HubSpot** catalog entry with the **Identity** choice
set to **User Identity**.

### Connect your credentials {#connect-speakeasy-credentials}

An organization admin opens **Settings > Sign-in > Credentials** and keeps
or turns on an enabled matching credential. If none exists, the admin selects
**Add credential** > **Each person's own account** > **New from scratch**,
confirms `https://mcp.hubspot.com` as the authorization server, enters the
client ID and required client secret from {#copy-client-credentials}, leaves
scopes blank, confirms the displayed redirect URI matches
`{{ gram.oauth.callback_url }}`, and adds the credential. If the server is
still disabled, the admin opens **Settings > General > Availability**, chooses
**Enabled**, saves, and continues if prompted.

Screenshot note: **Settings > Sign-in > Credentials** showing the configured
HubSpot credential with all values redacted.

When HubSpot authorization opens, use the intended account, grant the
permissions offered, and authorize the connection. HubSpot documents the
sequence but not the current exact labels for these authorization controls.

Closing pointer: "This guide covers setup only. For anything beyond it —
billing, tool behavior, limits — see HubSpot's MCP documentation at
https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server."

## Gotchas

### No scope selection — access follows tools and user permissions {#scopes-are-automatic}

There is no scopes step anywhere in the MCP connector flow; do not hunt
for one. Setup page, verbatim: "you don't explicitly define the connector's
scopes. Instead, available scopes are automatically determined by two
factors: The tools available in the MCP server at the time of
installation. The permissions that the user chooses to grant during
installation." And access is always capped per user: "All actions
respect your existing HubSpot user permissions. Users can only view and
modify records they have access to in HubSpot" — connecting through the
app never widens what an individual user can see or edit.

### Scope updates require users to re-install {#scope-updates-require-reinstall}

Setup page, verbatim: "As the MCP server's tools are updated, the
available scopes may change. In the event of scope updates, users who
have already installed the connector will need to re-install to grant any new
scopes." This happens in practice: when HubSpot shipped landing-page
tools (June 2026 rollup), existing connected users had to "reconnect or
re-authorize to grant the new permission scope. New connections prompt
for it automatically."

### Sensitive Data blocks activity objects {#sensitive-data-blocks-activities}

Setup page warning, verbatim: "If your HubSpot account has Sensitive
Data turned on, activity objects (such as calls, emails, meetings,
notes, and tasks) will be blocked from access through the MCP server."
The overview page adds that "The HubSpot MCP server doesn't allow access
to custom Sensitive Data Properties, including Personal Health
Information and other forms of Highly Sensitive Data." An account using
HubSpot's Sensitive Data features loses MCP access to all activity
records.

## Open questions

- **Which permission gates the Development workspace / MCP Auth Apps.**
  No HubSpot source names the permission required to see **Development**
  in the main navigation or to create an MCP connector. The KB
  user-permissions guide's **Developer tools access** (Account tab >
  Settings access; covers "app management" among "developer features")
  is the closest documented candidate — recorded as a flagged inference.
  The guide's only Super Admin requirement in this area is scoped to
  private apps, a different app type; whether Super Admin is required
  for MCP connectors is unknown.
- **End-user authorization control labels.** HubSpot documents that the
  user selects an account, grants permissions, and authorizes the
  connection, but the public setup page does not name the current buttons
  or show extractable labels for those controls. The Guide must direct the
  reader to complete HubSpot's on-screen prompts without inventing labels.

## Provenance

Source inventory from the sweep. HubSpot publishes three documentation
properties, all checked this run:

- **Developer docs — developers.hubspot.com** (source of truth for this
  guide): the connector and overview pages, the `ai-tools/mcp` landing page, and the developer
  changelog. `https://developers.hubspot.com/docs/llms.txt` now exists and
  was searched this run; it lists the remote-server guide and the
  separate local developer-server pages.
- **Product/admin KB — knowledge.hubspot.com**: no remote-MCP-server
  setup article exists; the MCP-adjacent articles there cover different
  products (HubSpot MCP Client for Breeze agents; HubSpot connectors for
  Claude/ChatGPT/Copilot — partner connectors, not the custom connector
  flow). Drawn from only for the user-permissions guide. No `/llms.txt`
  (404, observed this run).
- **Community forums — community.hubspot.com**: announcement mirror
  threads only; found in the sweep, not drawn from.
- (`www.hubspot.com/llms.txt` exists but indexes marketing content only;
  not drawn from.)

One entry per source drawn from:

- `https://developers.hubspot.com/docs/apps/developer-platform/build-apps/create-a-custom-mcp-connector`
  ("Create a custom MCP connector") — observed `2026-12-16T23:46:15Z`.
  Backs the current **Development > MCP Connectors** path, **Create MCP
  connector** control, **Name** / **Description** / **Redirect URL** /
  **Icon** fields, generated client credentials, automatic scopes, PKCE,
  Streamable HTTP transport, redirect-URL behavior, and end-user OAuth flow.
- `https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server`
  ("Overview of the remote HubSpot MCP server") — observed
  `2026-12-16T23:46:15Z`. HubSpot repurposed this URL from the former combined
  setup page to the server overview. Backs the endpoint, OAuth with PKCE,
  permission model, Sensitive Data restrictions, and the distinction from the
  local developer MCP server.
- `https://developers.hubspot.com/docs/build-with-ai/remote-mcp-server`
  ("Using the HubSpot MCP server") — observed `2026-12-16T23:46:15Z`.
  Backs the builder-oriented connection sequence and points to the custom
  connector page for full setup instructions.
- `https://developers.hubspot.com/docs/llms.txt` — observed
  `2026-12-16T23:46:15Z`. The index now lists **Using the HubSpot MCP server**
  as its remote-server guide and separates it from the local developer MCP
  server documentation.
- `https://developers.hubspot.com/ai-tools/mcp` ("HubSpot MCP Server") —
  observed `2026-12-16T23:46:15Z`. It now gives the current connector path,
  `https://mcp.hubspot.com`, OAuth with PKCE, and per-user permissions. The
  earlier pre-connector and admin-connects-first text is no longer present.
- `https://developers.hubspot.com/changelog/remote-hubspot-mcp-server-is-now-generally-available`
  (2026-04-13, updated 2026-04-15) — observed `2026-12-16T23:46:15Z`.
  Backs general availability to all HubSpot accounts and OAuth 2.1 with PKCE.
- `https://developers.hubspot.com/changelog/public-beta-self-service-mcp-auth-apps-for-the-hubspot-remote-mcp-server`
  (2026-01-20) — observed `2026-12-16T23:46:15Z`. Historical source for the
  self-service MCP Auth Apps launch and automatic installation permissions.
- `https://developers.hubspot.com/changelog/spring-2026-spotlight`
  (2026-04-14) — observed `2026-12-16T23:46:15Z`. Historical source for the
  remote server's GA launch and the then-current MCP Auth Apps public beta.
- `https://developers.hubspot.com/changelog/june-2026-rollup`
  (2026-06-29) — observed `2026-12-16T23:46:15Z`. Backs the need for existing
  users to reconnect or reauthorize when newly released tools add scopes.
- `https://knowledge.hubspot.com/user-management/hubspot-user-permissions-guide`
  — observed `2026-12-16T23:46:15Z`. The **Developer tools access** permission
  still covers app management, but MCP Connectors is not named; the Guide does
  not claim that this permission is the exact gate.
- Pulse catalog record `com.pulsemcp.mirror/hubspot`, title **HubSpot** —
  observed `2026-07-28T18:22:41Z` from the operator's Speakeasy MCP Catalog
  lookup. Backs catalog presence and the catalog-only add-server path.
- `https://mcp.hubspot.com/.well-known/oauth-protected-resource` and
  `https://mcp.hubspot.com/.well-known/oauth-authorization-server` — observed
  `2026-12-16T23:46:15Z`. The metadata remains unchanged: no dynamic client
  registration endpoint, no advertised scopes, and S256 PKCE support.
- `doctrine/speakeasy-setup.md` — observed `2026-12-16T23:46:15Z`. Backs the
  catalog add-server path, manual client registration, identity setup, and
  server availability steps.
