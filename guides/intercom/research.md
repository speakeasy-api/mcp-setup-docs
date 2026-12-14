---
research_version: 1
slug: intercom
researched_at: 2026-12-14T05:40:50Z
---

# Intercom — Research Dossier

Source ruling for this revision: Intercom's public MCP guide is authoritative
for regional server URLs, transport, server availability, and advertised
Dynamic Client Registration (DCR). Intercom's current Developer Hub guides are
authoritative for creating an app, enabling OAuth, exact permission labels,
callback requirements, and the authorization and token endpoints. The manual
Developer Hub app remains the primary setup path because it was operator-validated
and does not depend on Intercom allowlisting Speakeasy's shared callback. DCR
remains research-only until Speakeasy confirms that shared callback is
allowlisted and verifies the flow end to end. Because the reader chooses between
two fixed regional remote URLs, `speakeasy_add_server: custom-remote` selects
the Custom remote server path without misclassifying either URL as tenanted.

## Server facts

- **Remote URLs:** choose the endpoint matching the Intercom workspace:
  - US: `https://mcp.intercom.com/mcp`
  - EU: `https://mcp.eu.intercom.com/mcp`
  Intercom says `app.intercom.com` identifies a US-hosted workspace and
  `app.eu.intercom.com` identifies an EU-hosted workspace.
- **Region availability:** Intercom documents its MCP server for US- and
  EU-hosted workspaces. Australian-hosted workspaces are not supported.
  Requests to the EU endpoint are processed within the EU.
- **Transport:** `streamable-http`, called **Streamable HTTP** by Intercom and
  recommended over its deprecated SSE URLs.
- **Primary Authentication Option documented by this Guide:** OAuth with a
  pre-registered Intercom Developer Hub app. The Speakeasy AI Control Plane
  receives the app's **Client ID** and **Client secret** and uses:
  - Issuer URL: US `https://mcp.intercom.com`; EU `https://mcp.eu.intercom.com`
  - Authorization endpoint: US `https://app.intercom.com/oauth`; EU
    `https://app.eu.intercom.com/oauth`
  - Token endpoint: `https://api.intercom.io/auth/eagle/token`
  The US issuer and endpoint combination was validated by the operator for the
  manual flow; the EU values come from Intercom's documentation and the EU
  issuer metadata (2026-09-30) and are not operator-validated. Intercom's OAuth guide independently documents the
  US authorization endpoint and Eagle token endpoint.
- **Why manual registration is recommended:** Intercom's live MCP
  authorization-server metadata and current MCP guide advertise DCR, and
  `mise run catalogue:discover https://mcp.intercom.com/mcp` returns
  `authSetup: dcr` and `supportsDcr: true`. Intercom also requires every
  non-local callback to be allowlisted. Speakeasy's default callback is shared
  by customers, so allowlisting it is a one-time coordination task for
  Speakeasy rather than a per-workspace administrator step. The manual app flow
  is the validated path until that shared callback has been allowlisted and DCR
  has been verified end to end. Intercom publishes no allowlist turnaround time.
- **OAuth redirect requirement:** Intercom requires HTTPS redirect URLs and
  allows more than one through **Add redirect URL**. Register
  `{{ gram.oauth.callback_url }}`; operator validation confirms that it
  resolves to `https://app.getgram.ai/mcp/remote_login_callback`.
- **Minimum permissions for the validated read-only setup:**
  - **Read and list users and companies**
  - **Read conversations**
  - **Read one admin**
  - **Read and List articles**
  These are exact Developer Hub checkbox labels, and each exists in Intercom's
  current OAuth-scope documentation. The operator validated this least-
  privilege set. Intercom's MCP guide instead broadly says **Read and write
  articles** is required because the server also advertises article creation
  and update operations. With the minimum set above, article write operations
  are intentionally unavailable; select **Read and Write Articles** instead
  only when the organization intends to permit those operations.
- **Authorization behavior:** the user sees the permissions requested by the
  app and, after approval, Intercom redirects to the registered callback with
  an authorization code. Actual access remains subject to that user's Intercom
  permissions.
- **Plan and role gates:** Intercom's public MCP and OAuth pages do not name an
  MCP-specific paid plan or exact administrator role. Its app-creation guide
  says apps are created in the Developer Hub and that public-app developers
  use a development workspace. The person following this Guide therefore
  needs access to the Developer Hub and permission to create an app for the
  intended workspace.
- **Other supported authentication:** Intercom's MCP server also supports a
  Bearer access token. This Guide does not use it because Intercom says a
  private-app Access Token is password-equivalent and must not be given to a
  third-party app provider.

## Credential flow

An Intercom administrator creates one app in the Developer Hub, enables OAuth,
registers the Speakeasy callback, and grants the minimum permissions. Intercom
then exposes a **Client ID** and **Client secret** on the app's **Basic
Information** page.

| Speakeasy value | Origin |
| --- | --- |
| Client ID | Intercom Developer Hub app, **Basic Information** ({#copy-client-credentials}) |
| Client Secret (optional) | Intercom Developer Hub app, **Basic Information** ({#copy-client-credentials}) |
| Redirect URI registered with Intercom | `{{ gram.oauth.callback_url }}` in the app's **Redirect URLs** ({#configure-oauth}) |
| Issuer URL | US `https://mcp.intercom.com` (operator-validated); EU `https://mcp.eu.intercom.com` |
| Authorization endpoint | Intercom-documented US `https://app.intercom.com/oauth`; EU `https://app.eu.intercom.com/oauth` |
| Token endpoint | Intercom-documented `https://api.intercom.io/auth/eagle/token` |

Intercom's OAuth guide calls the generated values `client_id` and
`client_secret`. It does not say the secret is shown only once, so no one-time
copy warning is warranted from public documentation.

## Console walkthrough

The transition-complete path starts at Intercom's documented Developer Hub URL.
The prior region-selection anchor remains stable because it still determines
which MCP Server URL the reader adds later.

### Identify the workspace region {#identify-workspace-region}

- Open the intended Intercom workspace and inspect its browser URL.
- If its host is `app.intercom.com`, record the US remote
  `https://mcp.intercom.com/mcp`.
- If its host is `app.eu.intercom.com`, record the EU remote
  `https://mcp.eu.intercom.com/mcp`.
- If its host is `app.au.intercom.com`, stop: Intercom says its MCP server is
  not supported for Australian-hosted workspaces.
- Recovery: if sign-in cannot find the workspace, return to Intercom's sign-in
  page and select the data-host region matching the workspace URL. Intercom's
  current sign-in page labels the selector **Your account region** and offers
  **United States**, **Europe**, and **Australia**.
- Screenshot note: capture the intended workspace URL with tenant-identifying
  path details obscured, or the sign-in page with **Your account region**
  expanded.

### Create the OAuth app {#create-oauth-app}

- Open `https://app.intercom.com/a/apps/_/developer-hub`. This opens the
  **Developer Hub** at **Your Apps**.
- Click **New App**. Intercom's prose uses **New App**; its current
  documentation screenshot describes the highlighted control as **Create new
  app**.
- In the modal, enter an organization-approved app name and select the
  workspace the connection will access.
- Click **Create app**. Intercom creates the app, pre-installs it in the
  selected workspace, and opens the app configuration.
- Screenshot note: capture **Your Apps** with the new-app control and the
  creation modal showing the app-name and workspace choices, with identifying
  values obscured.

### Configure OAuth {#configure-oauth}

- In the created app, open **Authentication**.
- Select **Use OAuth**. Intercom says this reveals **Redirect URLs** and
  **Permissions**.
- Under **Redirect URLs**, select **Add redirect URL**.
- Enter `{{ gram.oauth.callback_url }}`. Intercom
  requires HTTPS; this value resolves to the operator-validated callback
  `https://app.getgram.ai/mcp/remote_login_callback`.
- Under **Permissions**, select:
  - **Read and list users and companies**
  - **Read conversations**
  - **Read one admin**
  - **Read and List articles**
- If article creation or update through the MCP server is explicitly required,
  select **Read and Write Articles** instead of **Read and List articles**.
- Complete the page's save or confirmation control. Intercom's public guide
  names and shows the fields but does not name that control.
- Screenshot note: capture **Authentication** with **Use OAuth** enabled,
  **Redirect URLs** showing the callback, and the four minimum permission
  checkboxes selected. Do not include a token or secret.

### Copy the client credentials {#copy-client-credentials}

- From **Authentication**, open the app's **Basic Information** page.
  Intercom documents this page as the location of the `client_id` and
  `client_secret`.
- Copy the **Client ID** and **Client secret** into a password manager for the
  Speakeasy setup.
- Screenshot note: capture **Basic Information** with the locations of the
  **Client ID** and **Client secret**, with both values fully redacted.

## Speakeasy setup

Canonical source: `doctrine/speakeasy-setup.md` (gram `main` commit
`68b3f78`), read 2026-09-30.

Per-guide values:

- Remote URL: the US or EU URL selected in {#identify-workspace-region}.
- Add-server path: Custom remote only because both URLs are region-specific
  (`tenanted: true`); ignore catalog presence. Render **Hosted remotely**.
- Authentication Option: OAuth with a pre-registered client → **User
  Identity**. **Client ID** and **Client secret** come from
  {#copy-client-credentials}; the callback is registered in {#configure-oauth}.
- Probe outcome (2026-09-30, both regions): `initialize` POST with
  `Accept: application/json, text/event-stream` returns 401 with
  `WWW-Authenticate: Bearer realm="OAuth", error="invalid_token"` and **no**
  `resource_metadata`. `/.well-known/oauth-protected-resource` (and the
  `/mcp`-suffixed form) returns 404. The create form therefore preselects
  **No Identity**; the reader must select **User Identity**. With no PRM,
  creation cannot configure identity, so the server is kept **Disabled** and
  the result points to **Settings > Identity**.
- PRM issuer: none (no PRM). The picker cannot discover or create a provider,
  so render the custom identity provider route.
- Issuer metadata (`/.well-known/oauth-authorization-server`, 2026-09-30):
  US issuer `https://mcp.intercom.com`, EU issuer `https://mcp.eu.intercom.com`;
  each advertises its own `/authorize`, `/token`, and `/register`
  (`registration_endpoint`, so DCR is advertised), no
  `client_id_metadata_document_supported` (no CIMD), auth methods
  `client_secret_basic`, `client_secret_post`, `none`. Operator validation
  found DCR fails unless Intercom allowlists the callback, so automatic
  registration is not used.
- Custom provider values (New Remote Identity Provider):
  - **Issuer URL**: US `https://mcp.intercom.com`; EU
    `https://mcp.eu.intercom.com` (from each region's issuer metadata).
  - **Authorization Endpoint**: US `https://app.intercom.com/oauth`; EU
    `https://app.eu.intercom.com/oauth` (Intercom's Setting up OAuth page,
    re-read 2026-09-30).
  - **Token Endpoint**: `https://api.intercom.io/auth/eagle/token` for every
    region (Intercom's Setting up OAuth page shows one token endpoint).
  - Do not click **Discover**: it fills the MCP issuer's `/authorize` and
    `/token`, which the operator found do not work with the manual app.
  - The US values were operator-validated; the EU values are documented but
    not operator-validated.
- Registration choice: a **Manual** client created under the custom provider's
  **Add Client** (**Client Type** **Manual**, **Client ID**, **Client Secret
  (optional)** (required by Intercom), **Scope (override)** empty, confirm
  **Redirect URI**), then **Existing client** on the server's **Settings >
  Identity**. Auto-Configure (DCR) is advertised but fails.
- Scope string: none. Permissions are chosen on the Intercom app, and there is
  no PRM scope list for a blank value to expand to, so **Scope (override)**
  stays empty.
- Server Availability: finish with **Settings > Danger Zone > Server
  Availability** → **Enable MCP server**.
- Further reading: `https://developers.intercom.com/docs/guides/mcp`.

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select
**MCP**, then click **Add new** to open **Add MCP server**. Choose **Hosted
remotely**. On **New remote MCP server**, paste the regional remote URL
selected in {#identify-workspace-region} into **MCP server URL**, leave **User
session issuer** at its default, and click **Verify connectivity**. Under
**Identity**, change the preselected **No Identity** to **User Identity**,
leave **Guardrails** off, and click **Save**. The server is kept **Disabled**;
setup continues in **Settings > Identity**.

Screenshot note: capture **New remote MCP server** after verification with the
Intercom remote URL and **User Identity** selected.

### Connect your credentials {#connect-speakeasy-credentials}

In **Settings > Identity**, select **User Identity**, open **Choose an identity
provider**, and click **Create a custom identity provider** (opens **Remote
Identity Providers**). Click **New Remote Identity Provider**, enter the
region's **Issuer URL**, **Authorization Endpoint**, and **Token Endpoint**
above, keep the derived **Slug**, and click **Create**. On the provider, click
**Add Client**: **Client Type** **Manual**, **Client ID**, **Client Secret
(optional)**, leave **Scope (override)** empty, confirm **Redirect URI**
matches `{{ gram.oauth.callback_url }}` registered in {#configure-oauth}, and
click **Create**. Back in the server's **Settings > Identity**, select that
provider, choose **Existing client**, pick the client under **Client**, and
click **Save** (confirm with **Save changes** when asked). Then turn on
**Enable MCP server** under **Settings > Danger Zone > Server Availability**.

Screenshot note: capture **New Remote Identity Provider** with the Intercom
issuer and endpoints, and **Settings > Identity** with the provider and
**Existing client** selected. Fully redact the Client ID and Client Secret.

When a person first needs Intercom access, they complete Intercom's browser
authorization prompts with the intended workspace account. Intercom says the
screen presents the requested permissions but does not publish the current
button labels.

Closing pointer: "This guide covers setup only. For anything beyond it —
billing, tool behavior, limits — see Intercom's MCP documentation at
https://developers.intercom.com/docs/guides/mcp."

## Open questions

- **App-creation field labels:** Intercom's public app-creation documentation
  requires an app name and workspace selection but does not publish the exact
  labels for those fields. The Guide must describe those inputs conceptually
  without inventing labels.
- **Intercom authorization-screen labels:** Intercom documents the browser
  authorization behavior but not the current sequence or exact approval-button
  labels. The Guide must direct the reader to complete the on-screen prompts
  without inventing labels.
- **OAuth page save control:** Intercom's public OAuth guide names and shows
  **Use OAuth**, **Redirect URLs**, **Add redirect URL**, and the permission
  checkboxes, but does not name the control that persists changes.
- **EU token endpoint:** Intercom documents one token endpoint,
  `https://api.intercom.io/auth/eagle/token`, for all regions. A regional host
  `https://api.eu.intercom.io/auth/eagle/token` also answers (404 "Client not
  found" to a dummy client on 2026-09-30). The EU path has not been
  operator-validated; confirm which token host an EU app accepts.
- **DCR allowlisting process:** operator validation established that DCR needs
  callback allowlisting, but Intercom publishes no request path, eligibility
  rule, or turnaround time. Manual OAuth remains the recommended path.

## Provenance

Source inventory from the sweep:

- **Developer documentation — `developers.intercom.com`:** primary MCP,
  Developer Hub, authentication, and OAuth-scope documentation.
  `https://developers.intercom.com/llms.txt` exists and was searched.
- **Product/admin support — `www.intercom.com/help/en`:** current regional
  hosting documentation. Its `/help/en/llms.txt` property is not published.
- **Intercom application — `app.intercom.com`:** public sign-in and Developer
  Hub entry URLs; authenticated configuration was not live-probed.
- **Official GitHub documentation mirror —
  `github.com/intercom/intercom-mcp-server`:** found in the prior sweep but
  not used because its README was stale relative to the live MCP guide.
- **Speakeasy setup doctrine — `doctrine/speakeasy-setup.md`:** canonical
  Speakeasy-side flow and fixed anchors.

Sources drawn from:

- `https://developers.intercom.com/docs/guides/mcp` ("Model Context Protocol
  (MCP)") — observed `2026-12-14T05:40:50Z`. Backs US/EU URLs and availability,
  Australian exclusion, Streamable HTTP, OAuth and Bearer alternatives, DCR,
  the shared redirect allowlist behavior, the browser authorization behavior,
  and the public MCP page's broader **Read and write articles** recommendation.
- `https://developers.intercom.com/docs/build-an-integration/getting-started`
  and its `.md` representation — observed `2026-07-29T15:06:51Z`. Back the
  Developer Hub URL and **Your Apps**, **New App**, **Create app**, app-name,
  workspace-selection, and pre-install behavior.
- `https://developers.intercom.com/docs/build-an-integration/learn-more/authentication/setting-up-oauth`
  and its `.md` representation — observed `2026-07-29T15:06:51Z`. Back **Use
  OAuth**, **Authentication**, **Redirect URLs**, HTTPS, **Add redirect URL**,
  permissions, **Basic Information**, Client ID/secret, the US authorization
  endpoint, callback behavior, and the Eagle token endpoint.
- `https://developers.intercom.com/docs/build-an-integration/learn-more/authentication/oauth-scopes`
  — observed `2026-07-29T15:06:51Z`. Backs exact permission labels and their
  access meanings.
- `https://developers.intercom.com/docs/build-an-integration/learn-more/authentication`
  — observed `2026-07-29T15:06:51Z`. Backs the private Access Token warning and
  OAuth-versus-token distinction.
- `https://developers.intercom.com/llms.txt` — observed
  `2026-07-29T15:06:51Z`. Backs developer-property sweep coverage.
- `https://www.intercom.com/help/en/articles/6124430-regional-data-hosting`
  ("Regional Data Hosting") — observed `2026-07-29T15:06:51Z`. Backs the
  workspace-host mapping and wrong-region sign-in recovery.
- `https://app.intercom.com/admins/sign_in` — observed
  `2026-07-29T15:06:51Z`. Backs the current region-selector labels.
- `https://mcp.intercom.com/.well-known/oauth-authorization-server` and
  `https://mcp.eu.intercom.com/.well-known/oauth-authorization-server` —
  observed `2026-12-14T05:40:50Z`. Confirm that each regional MCP issuer
  advertises DCR and separate `/authorize` and `/token` endpoints, and no CIMD.
- `https://mcp.intercom.com/mcp` and `https://mcp.eu.intercom.com/mcp` probes
  and their path-specific protected-resource metadata — observed
  `2026-12-14T05:40:50Z`. Both return 401 with a `resource_metadata` challenge;
  the metadata names the matching regional issuer and `mcp operator` scopes.
- Operator validation recorded for this run — observed
  `2026-07-29T15:06:51Z`. Backs DCR callback-allowlist failure, the recommended
  manual OAuth path, callback URL, validated issuer/authorization/token values,
  and the least-privilege permission set.
- `doctrine/speakeasy-setup.md` — observed `2026-09-30`. Backs the
  canonical Speakeasy skeleton, fixed anchors, exact common labels, and
  tenanted Custom-remote path selection.
