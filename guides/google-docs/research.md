---
research_version: 1
slug: google-docs
researched_at: 2026-12-18T04:51:33Z
---

# Google Docs — Research Dossier

## Server facts

- **Selected remote URL:** `https://docsmcp.googleapis.com/mcp/v1self`. Google
  publishes `/mcp/v1` as the primary endpoint for hosts that support MCP form
  elicitation and `/mcp/v1self` as a limited fallback for hosts that do not.
  The Speakeasy AI Control Plane cannot display Google's form-elicitation
  prompts, so this guide selects the fallback. Both URLs are shared public
  endpoints and are not tenanted.
- **Self-mode limits:** `/mcp/v1self` exposes `read_doc` and `update_doc`, but
  only calls and results that work without form elicitation under the active
  policy. A call can still require approval based on policy or its target
  resource. In particular, an edit to a shared document can be blocked instead
  of prompting. `/mcp/v1` exposes the full tool behavior but is unsuitable
  until the host supports form elicitation.
- **Transport:** Google labels the remote transport **HTTP**. Metadata uses the
  schema's `streamable-http` value for this remote HTTP MCP endpoint.
- **Launch stage:** Generally Available. Google's shared Workspace MCP setup
  page includes Docs among the generally available servers; Developer Preview
  enrollment is now limited to Classroom and Universal Search.
- **Enablement:** Enable **Google Docs API** (`docs.googleapis.com`) and
  **Docs MCP API** (`docsmcp.googleapis.com`) in the Google Cloud project that
  owns the OAuth client. Enabling services requires appropriate Service Usage
  permissions; **Service Usage Admin**
  (`roles/serviceusage.serviceUsageAdmin`) provides them.
- **Authentication Option:** OAuth 2.0 with a manually registered client. The
  Speakeasy AI Control Plane is internet-hosted, so create a **Web
  application** client. Google states that its remote MCP servers do not
  support Dynamic Client Registration or OAuth Client ID Metadata Documents.
- **Access:** Google Workspace MCP servers do not require **MCP Tool User**.
  Each connecting user authorizes the configured OAuth scopes and needs access
  to the Docs resources they will use; the server inherits that user's
  permissions and data-governance controls.
- **OAuth discovery:** Protected-resource metadata is published at
  `https://docsmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1self`.
  It names `https://accounts.google.com/` as the authorization server, so the
  Control Plane can offer discovered endpoints. Client registration remains
  manual.
- **Scopes required by the Docs MCP setup page:**
  - `https://www.googleapis.com/auth/drive.readonly`
  - `https://www.googleapis.com/auth/drive.file`
  - `https://www.googleapis.com/auth/documents.readonly`
  - `https://www.googleapis.com/auth/documents`
- The Docs API scope inventory classifies `drive.file` as non-sensitive, both
  `documents` scopes as sensitive, and `drive.readonly` as restricted.
- **Audience and testing:** For a multi-user deployment, select **Internal**
  when available for the Google Workspace organization; otherwise select
  **External**. Select **Personal** only when the creator account will
  permanently be the sole user; Personal cannot later be changed to Internal
  or External. For an External app in **Testing**, add every account that will
  connect under **Test users**. Testing permits up to 100 listed test users, and
  their authorizations for these scopes expire seven days after consent.
  Unverified apps that present the warning screen also have a lifetime cap of
  100 new users.
- **Workspace policy gate:** Workspace API controls can restrict high-risk
  scopes or block unconfigured apps. When those controls apply, a **Service
  Settings administrator** must configure access for the OAuth client.
- No Google Docs MCP-specific paid plan or license requirement is stated in the
  public provider documentation.
- Google requires deployments to screen prompts and responses for indirect
  prompt injection with Model Armor or an organization-documented alternative.
  This is a deployment safeguard rather than a first-connection console step.

## Credential flow

Create one OAuth 2.0 client with **Application type** set to **Web
application**. Enter the callback template directly under **Authorized
redirect URIs**:

```
{{ gram.oauth.callback_url }}
```

| Speakeasy field | Provider origin |
| --- | --- |
| Client ID | **OAuth 2.0 client created** in {#copy-client-credentials} |
| Client Secret | **Client secrets** in {#copy-client-credentials}; copy when shown and store securely |

The Control Plane's **Identity** section does not display the redirect URI,
so this registration is the only callback check. Each connecting user completes
Google's browser authorization using the account whose Docs permissions should
apply.

## Console walkthrough

Sign in to the Google Cloud console, select the project that will own the OAuth
client, enable both APIs, configure **Google Auth platform**, create the client,
copy its credentials, and conditionally allow it in the Google Admin console.

### Enable the Docs MCP APIs {#enable-docs-mcp-apis}

- Open [console.cloud.google.com](https://console.cloud.google.com). On the
  toolbar, open the resource selector and select the intended project.
- Open **APIs & Services** > **Library**. Open **Google Docs API**, then click
  **Enable**.
- Return to **Library**. Open **Docs MCP API**, then click **Enable**.
- If **Enable** is unavailable, obtain the required Service Usage permissions
  from the project administrator before continuing.
- Values entered: none. Values copied: none.
- Screenshot note: **Docs MCP API** showing its enabled state.

### Configure the OAuth consent screen {#configure-oauth-consent}

- Before starting, obtain approved support and contact email addresses. Google
  says the OAuth consent screen cannot be removed after configuration.
- Open **Google Auth platform** > **Branding**. If **Google Auth Platform not
  configured yet** appears, click **Get Started**.
- Under **App Information**, enter `Docs MCP Server` in **App name**, select an
  approved **User support email**, and click **Next**.
- Under **Audience**, select **Internal**. If **Internal** is unavailable,
  select **External**. Click **Next**.
- Under **Contact Information**, enter an approved monitored **Email address**,
  then click **Next**.
- Under **Finish**, review the Google API Services User Data Policy. With the
  organization's approval, select **I agree to the Google API Services: User
  Data Policy**, click **Continue**, and click **Create**.
- If Google Auth platform was already configured, review **Branding**,
  **Audience**, and **Data Access** instead of repeating the wizard.
- Open **Data Access** > **Add or Remove Scopes**. Under **Manually add
  scopes**, enter the four scope URLs listed under Server facts, click **Add to
  Table**, click **Update**, and then click **Save**.
- If the app is External and in **Testing**, open **Audience**. Under **Test
  users**, click **Add users**, enter every account that will connect, and click
  **Save**.
- Continue to **Google Auth platform** > **Clients**.
- Values entered: app name, support email, audience, contact email, four scopes,
  and conditional test-user addresses. Values copied: none.
- Screenshot note: **Data Access** showing the four configured scopes.

### Create the OAuth client {#create-oauth-client}

- Open **Google Auth platform** > **Clients**, then click **Create client**.
- Set **Application type** to **Web application**. In **Name**, enter a
  recognizable name such as `Speakeasy AI Control Plane`.
- Under **Authorized redirect URIs**, click **+ Add URI**. In **URIs**, enter:

  ```
  {{ gram.oauth.callback_url }}
  ```

- Select **Use this client for an AI-powered agent** before clicking **Create**. See [Manage OAuth Clients: Configure OAuth Clients for AI Agents](https://support.google.com/cloud/answer/15549257#agentic-client) (observed 2026-12-10).
- Before clicking **Create**, prepare secure storage. Google's MCP
  authentication documentation says the client secret can be copied only once.
- Click **Create** and keep **OAuth 2.0 client created** open.
- Values entered: client name and callback template. Values copied: none.
- Screenshot note: **Create client** with **Web application** and the callback
  template under **Authorized redirect URIs**.

### Copy the client credentials {#copy-client-credentials}

- Copy **Client ID** from **OAuth 2.0 client created** to secure storage.
- Under **Client secrets**, copy **Client secret** when it is shown and store it
  securely beside the Client ID.
- If the one-time secret is lost during setup, delete that secret and create a
  new one before continuing.
- If Workspace API controls restrict the requested data or unconfigured apps,
  continue to {#allow-workspace-oauth-client}. Otherwise continue to
  {#add-server-in-speakeasy}.
- Values copied: Client ID and Client Secret for
  {#connect-speakeasy-credentials}.
- Screenshot exception: do not capture a dialog that contains a secret.

### Allow the OAuth client in restricted organizations {#allow-workspace-oauth-client}

Use this step only when Workspace API controls restrict high-risk Drive and
Docs scopes or block unconfigured apps.

- Sign in to [admin.google.com](https://admin.google.com) with **Service
  Settings administrator** access. Open **Security** > **Access and data
  control** > **API controls**.
- Click **Manage App Access**. Under **Configured apps**, click **Configure new
  app**.
- Enter the Client ID from {#copy-client-credentials}, click **Search**, and
  select the matching app.
- Select the organizational units whose users will connect, then click
  **Continue**.
- Choose the access approved by the security owner: **Trusted**, or **Specific
  Google data** with the Docs MCP scopes and any Google sign-in scopes the app
  requests.
- Click **Continue**, review the settings, and click **Finish**. Google says
  changes can take up to 24 hours, though they usually apply sooner.
- Continue to {#add-server-in-speakeasy}.
- Values entered: Client ID, organizational units, and approved access level.
  Values copied: none.
- Screenshot note: the access review with the Client ID redacted.

## Speakeasy setup

Transcluded from `doctrine/speakeasy-setup.md` (gram `main` `68b3f78`),
re-rendered at `2026-09-30T21:25:45Z`. The fixed anchors are carried verbatim. This replaces
the retired **Authentication** / **Attach Remote Identity Provider** flow.

Per-guide values:

- Remote URL: `https://docsmcp.googleapis.com/mcp/v1self` (shared public
  fallback endpoint, not tenanted). The Control Plane cannot display Google's
  form-elicitation prompts, so `/mcp/v1` is not selected.
- Add-server path: Custom remote only (**Hosted remotely**). `speakeasy_add_server: custom-remote` is preserved (Pulse
  snapshot had no confident exact catalog match).
- Authentication Option: `oauth-client` (OAuth) → **User Identity**. Client
  ID and Client secret come from {#copy-client-credentials}.
- Probe outcome (`2026-12-18T04:51:33Z`): an unauthenticated JSON-RPC
  `initialize` POST to `/mcp/v1self` with `Accept: application/json,
  text/event-stream` returned HTTP 200 with a result (protocol `2025-06-18`),
  not a 401. The create form therefore preselects **No Identity**; the reader
  must select **User Identity**.
- PRM: `https://docsmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1self`
  names issuer `https://accounts.google.com/`. The dashboard's discovery
  probes this path-suffixed location (the origin-root location returns an
  error), so the provider picker preselects the Google provider or badges it
  **Will be created**.
- Registration: `https://accounts.google.com/.well-known/oauth-authorization-server`
  advertises no `registration_endpoint` and no
  `client_id_metadata_document_supported`; Google states its remote MCP
  servers support neither DCR nor CIMD. The dashboard defaults to **Manual**
  (or **Existing client** when one exists). Registration choice: **Manual**.
  Automatic configuration at creation cannot register a client, so the server
  is saved **Disabled** and must be enabled under **Settings > Danger Zone >
  Server Availability** after the Identity section is saved.
- Token endpoint auth: the issuer advertises `client_secret_post` and
  `client_secret_basic`; the dashboard picks the method automatically.
- PRM `scopes_supported`: `https://www.googleapis.com/auth/drive.readonly`,
  `https://www.googleapis.com/auth/documents.readonly`,
  `https://www.googleapis.com/auth/drive`,
  `https://www.googleapis.com/auth/drive.file`, and
  `https://www.googleapis.com/auth/documents`. This is broader than the
  consent-screen configuration (full `drive`), so **Scope** must not be left
  blank.
- Scope string for **Advanced > Scope** (space-separated, one line):
  `https://www.googleapis.com/auth/drive.readonly https://www.googleapis.com/auth/drive.file https://www.googleapis.com/auth/documents.readonly https://www.googleapis.com/auth/documents`
- Further-reading URL: the provider's MCP setup page listed in Provenance.

### Add the server in Speakeasy {#add-server-in-speakeasy}

Under **MCP Gateway**, select **MCP**, click **Add new**, and choose **Hosted
remotely**. On **New remote MCP server**, paste `https://docsmcp.googleapis.com/mcp/v1self` into **MCP server
URL**, leave **User session issuer** at its default, and click **Verify
connectivity**. Under **Identity**, select **User Identity** (the page
preselects **No Identity** for this 200-unauthenticated server). Leave
**Guardrails** off if it appears, then click **Save**. The result keeps the
server **Disabled** and says to finish setup in **Settings > Identity**; this
is expected for Manual registration.

Screenshot note: **New remote MCP server** with the URL verified and **User
Identity** selected.

### Connect your credentials {#connect-speakeasy-credentials}

Open **Settings** > **Identity**. Confirm **User Identity**. In **Choose an
identity provider**, confirm the Google provider (`https://accounts.google.com/`)
or pick it via **Search identity providers…**. Choose **Manual**. Paste
**Client ID** and **Client secret** from {#copy-client-credentials}; Google requires the
secret despite the "Optional" placeholder. Under **Advanced > Scope**, enter the
scope string above and do not leave it blank. Click **Save**. Then open
**Settings > Danger Zone > Server Availability** and turn on **Enable MCP
server** so it shows **Enabled**.

This surface does not display the redirect URI; {#create-oauth-client}
registers `{{ gram.oauth.callback_url }}` directly.

On first use, Google's browser authorization prompt appears. The account must
be able to access the intended Google Docs and, for an External app in
**Testing**, be listed under **Test users**.

Screenshot note: **Settings > Identity** with **User Identity**, the Google
provider, and **Manual** selected; values redacted.

## Research limitations

- The product-specific setup page requires `drive.file`, while live
  protected-resource metadata advertises broad `drive` and omits `drive.file`.
  The guide follows the explicit Docs MCP setup page because it is the
  task-specific provider instruction. This is safely hedgeable and not an
  operator decision.
- Google's MCP authentication page requires copying a client secret for a web
  client, while the generic Workspace credentials page says web applications do
  not use client secrets. The guide follows the MCP-specific sources.
- The generic credentials page describes **Use this client for an AI-powered
  agent** as optional, while the Workspace MCP security page requires it for
  Workspace MCP clients. The guide follows the MCP-specific requirement.
- Google calls the transport HTTP but does not name the MCP transport revision
  on the product page. The metadata value uses the schema-supported
  `streamable-http` normalization for the remote HTTP MCP endpoint.
- A direct unauthenticated `initialize` probe confirmed the self-mode endpoint
  and protected-resource metadata. Tool discovery exposes both `read_doc` and
  `update_doc`, but the provider's elicitation guide remains the authority for
  policy-dependent call and result restrictions.
- The provider documentation does not state a Google Docs MCP-specific paid
  plan or license gate. `https://developers.google.com/llms.txt` was not
  available during the documentation sweep.

## Operator decisions

None.

## Provenance

Source inventory from the sweep: Google Workspace developer documentation
(`developers.google.com`, drawn from); Google Cloud documentation
(`docs.cloud.google.com`, drawn from); Google Workspace Admin Help
(`support.google.com/a`, drawn from); Google Auth Platform Help
(`support.google.com/cloud`, drawn from); Google Codelabs
(`codelabs.developers.google.com`, swept but not drawn from). The
`developers.google.com` machine-readable index was unavailable.

All sources below were first observed at `2026-08-29T15:13:21Z`:

- `https://developers.google.com/workspace/docs/api/guides/configure-mcp-server`
  — endpoint, HTTP transport, API enablement, OAuth flow, four scopes, audience,
  client registration, and security warning.
- `https://developers.google.com/workspace/guides/configure-mcp-servers` —
  corroborating Workspace MCP endpoint, services, scopes, and OAuth labels.
- `https://developers.google.com/workspace/guides/configure-oauth-consent` —
  consent configuration, audience, data access, and test users.
- `https://developers.google.com/workspace/guides/create-credentials` — generic
  Workspace OAuth client labels and the documented client-secret conflict.
- `https://developers.google.com/workspace/guides/enable-apis` — API Library
  navigation and enablement labels.
- `https://developers.google.com/workspace/docs/api/auth` — scope meanings and
  sensitivity classifications.
- `https://developers.google.com/workspace/guides/configure-mcp-security` —
  indirect prompt-injection safeguards.
- `https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers` — DCR
  limitation, required MCP role, web-client flow, callback requirement, and
  one-time client secret.
- `https://docs.cloud.google.com/service-usage/docs/enable-disable` — Service
  Usage Admin role and service enablement.
- `https://support.google.com/a/answer/7281227?hl=en` — Service Settings
  administrator privilege, API controls, and app access levels.
- `https://support.google.com/cloud/answer/15549945` — External testing,
  seven-day authorization expiry, and user cap.
- `https://docsmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1`
  — original resource URL, authorization server, bearer method, and advertised
  scopes.
- `https://accounts.google.com/.well-known/oauth-authorization-server` —
  authorization and token endpoints; no dynamic registration endpoint.
- `doctrine/speakeasy-setup.md` — Control Plane labels and fixed anchors.
- Credential-free Pulse snapshot — no confident exact Google Docs MCP catalog
  match; safe Custom remote override retained.

Re-observed at `2026-12-18T03:24:20Z` (scheduled revalidation):

- `https://developers.google.com/workspace/guides/configure-oauth-consent`
- `https://developers.google.com/workspace/guides/create-credentials`
- `https://developers.google.com/workspace/guides/enable-apis`
- `https://developers.google.com/workspace/docs/api/auth`
- `https://developers.google.com/workspace/guides/configure-mcp-security`
- `https://docs.cloud.google.com/service-usage/docs/enable-disable`
- `https://support.google.com/a/answer/7281227?hl=en`
- `https://support.google.com/cloud/answer/15549945`

The current pages retain the documented console paths, scope
classifications, security requirement, access levels, test-user limit, and
seven-day testing authorization expiry. The audience page now documents a
**Personal** option for permanent single-user deployments; this guide retains
the multi-user Internal-or-External flow and explains when Personal applies.
The broader Workspace MCP documentation now classifies Docs as generally
available and no longer requires Developer Preview enrollment or MCP Tool User,
so those obsolete steps were removed.

Re-observed at `2026-12-18T04:51:33Z` after review:

- `https://developers.google.com/workspace/guides/mcp-elicitation` — primary
  form-elicitation endpoint, limited self-mode fallback, and policy-dependent
  approval behavior.
- `https://developers.google.com/workspace/docs/api/reference/mcp` — Docs
  `/mcp/v1` and `/mcp/v1self` endpoints and their `read_doc` and `update_doc`
  toolsets.
- `https://docsmcp.googleapis.com/mcp/v1self` and its path-suffixed
  protected-resource metadata — successful initialize response, issuer, bearer
  method, and advertised scopes.
Re-observed at `2026-09-30T21:25:45Z` (identity-section refresh): the product MCP setup page,
`https://developers.google.com/workspace/guides/configure-mcp-servers`,
`https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers`, the MCP
endpoint `initialize` probe, the path-suffixed PRM, Google's
authorization-server metadata, and `doctrine/speakeasy-setup.md` (gram
`68b3f78`). Newly drawn from:
