---
research_version: 1
slug: google-sheets
researched_at: 2026-12-18T00:00:00Z
---

# Google Sheets — Research Dossier

## Server facts

- Primary remote URL: `https://sheetsmcp.googleapis.com/mcp/v1`. Google documents
  `https://sheetsmcp.googleapis.com/mcp/v1self` as a limited fallback for MCP
  hosts that cannot show form-elicitation approval prompts. The fallback omits
  tools that always require approval, and specific remaining calls can still
  require approval and fail in a host without elicitation support.
- Transport: `streamable-http`. Google labels it **HTTP**. A direct MCP
  `initialize` request over HTTPS POST returned HTTP 200 and an MCP JSON
  response during this run.
- Launch stage: Generally Available. Google announced general availability on
  November 24, 2026. The current Sheets-specific and shared Workspace setup
  pages require a Google Cloud project but not Developer Preview enrollment.
- Enable both **Google Sheets API** (`sheets.googleapis.com`) and
  **Sheets MCP API** (`sheetsmcp.googleapis.com`) in one Google Cloud
  project. Enabling APIs requires `serviceusage.services.enable`, normally
  supplied by **Service Usage Admin** or **Owner**.
- Authentication Option: OAuth 2.0 with a manually registered
  **Web application** client, **Client ID**, and **Client secret**. Google and
  Google Cloud MCP servers do not support Dynamic Client Registration or OAuth
  Client ID Metadata Documents.
- Google Workspace MCP servers do not require **MCP Tool User**. Each
  connecting user authorizes the configured OAuth scopes, and the Sheets server
  respects that user's existing Google Sheets and Drive permissions and
  governance controls.
- Google's Sheets setup page requires these scopes:
  - `https://www.googleapis.com/auth/drive.readonly`
  - `https://www.googleapis.com/auth/drive.file`
  - `https://www.googleapis.com/auth/spreadsheets.readonly`
  - `https://www.googleapis.com/auth/spreadsheets`
- Protected-resource metadata is available at
  `https://sheetsmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1`
  and names `https://accounts.google.com/` as the authorization server.
- Google requires Workspace MCP applications to screen prompts and responses
  for malicious content or prompt injection. Model Armor is one option; an
  organization can use another documented solution.
- Speakeasy MCP Catalog lookup: absent for `google-sheets` and `google sheets`.
  Render only **Custom remote server**. The URL is shared, not tenanted, and
  catalog presence is not an open question.

## Credential flow

An administrator uses one Google Cloud project for API enablement, the OAuth
consent screen, and the OAuth client. They need permission to enable services,
configure Google Auth Platform, and create OAuth credentials. Each connecting
user needs access to the intended spreadsheets and authorizes the configured
OAuth scopes.

Create a **Web application** OAuth client. Enter
`{{ gram.oauth.callback_url }}` directly under **Authorized redirect URIs**.
The resulting values for the Speakeasy AI Control Plane are:

| Value | Google origin |
| --- | --- |
| Client ID | **OAuth 2.0 client created** in {#copy-oauth-credentials} |
| Client Secret | **Client secrets** in {#copy-oauth-credentials}; copyable once |

For an **External** audience in **Testing**, add every connecting account under
**Test users**. Testing supports up to 100 test users, and each authorization
expires seven days after consent. **Internal** is available only to projects
associated with a Google Cloud organization and limits authorization to that
organization.

## Console walkthrough

Sign in at `https://console.cloud.google.com`. In the console toolbar, use the
resource selector to select the project that will own this configuration. Keep
that project selected throughout the Google steps.

### Enable the Google Sheets APIs {#enable-google-sheets-apis}

- Open **APIs & Services** > **API Library**.
- In **Search for APIs & Services**, search for `Google Sheets API`, open
  **Google Sheets API**, and click **Enable**. If already enabled, continue.
- Reopen **APIs & Services** > **API Library**. Search for
  `Sheets MCP API`, open **Sheets MCP API**, and click
  **Enable**. If already enabled, continue.
- Permission gate: the administrator needs
  `serviceusage.services.enable`, normally through **Service Usage Admin** or
  **Owner**.
- Result and transition: both required services are enabled. Next, configure
  the OAuth consent screen.
- Values entered: the two API names. Values copied: none.
- Screenshot note: **Sheets MCP API** showing its enabled state.

### Configure the OAuth consent screen {#configure-oauth-consent}

- Warning: Google says an OAuth consent screen cannot be removed after it is
  configured.
- Open **Google Auth Platform** > **Branding**. If the page says
  **Google Auth Platform not configured yet**, click **Get Started**.
- In the first-time wizard:
  1. Under **App Information**, enter `Sheets MCP Server` in **App name**,
     choose a monitored **User support email**, and click **Next**.
  2. Under **Audience**, select **Internal** if all connecting users belong to
     the project's organization. Otherwise select **External**. Click
     **Next**.
  3. Under **Contact Information**, enter a monitored **Email address**, then
     click **Next**.
  4. Under **Finish**, review the Google API Services User Data Policy. With
     application or security-owner approval, select **I agree to the Google API
     Services: User Data Policy**, click **Continue**, and click **Create**.
- If Google Auth Platform was already configured, retain its approved
  **Branding** and **Audience** and continue to **Data Access**.
- Open **Data Access** and click **Add or Remove Scopes**.
- Under **Manually add scopes**, paste the four scope URLs from Server facts.
  Click **Add to Table**, click **Update**, and then click **Save**.
- For an **External** app in **Testing**, open **Audience**. Under
  **Test users**, click **Add users**, enter each connecting user's email, and
  click **Save**.
- Result and transition: connecting users can authorize the required Sheets
  and Drive access. Next, create the OAuth client.
- Values entered: app and contact information, audience, four scopes, and
  applicable test-user emails. Values copied: none.
- Screenshot note: **Data Access** with all four scopes selected.
- Recovery: after a Testing authorization expires, the user remains a test
  user but must complete browser authorization again.

### Create the OAuth client {#create-oauth-client}

- Open **Google Auth Platform** > **Clients**, then click **Create Client**.
- In **Application type**, select **Web application**.
- In **Name**, enter a recognizable name such as
  `Speakeasy AI Control Plane`.
- Under **Authorized redirect URIs**, click **+ Add URI** and enter
  `{{ gram.oauth.callback_url }}` in **URIs**. **Authorized JavaScript
  origins** is not needed for this hosted server-side flow.
- Select **Use this client for an AI-powered agent** before clicking **Create**. See [Manage OAuth Clients: Configure OAuth Clients for AI Agents](https://support.google.com/cloud/answer/15549257#agentic-client) (observed 2026-12-18).
- Warning: prepare an approved secret store before clicking **Create**. The
  next dialog permits the client secret to be copied only once.
- Click **Create**. This opens **OAuth 2.0 client created**.
- Values entered: application type, name, and callback URL.
- Screenshot note: **Create Client** with **Web application** and the callback
  template under **Authorized redirect URIs**.

### Copy the OAuth credentials {#copy-oauth-credentials}

- In **OAuth 2.0 client created**, copy **Client ID** to the secret store.
- Under **Client secrets**, copy **Client secret** to the same store. Google
  says it can be copied only once.
- Keep both values for {#connect-speakeasy-credentials}, then return to the
  Speakeasy AI Control Plane.
- Values copied: Client ID and Client secret to matching Speakeasy fields.
- Screenshot exception: do not capture a dialog containing a one-time secret.
- Recovery: if the secret is missed, Google says to delete it and create a new
  one before continuing.

## Speakeasy setup

Transcluded from `doctrine/speakeasy-setup.md`, whose dashboard labels were
checked against `speakeasy-api/aicp` `main` at
`47051c969bc874b43e70533dad6353f7ea5b4437`, observed on `2026-12-18`.
The fixed anchors are carried verbatim.

Per-guide values:

- Primary remote URL: `https://sheetsmcp.googleapis.com/mcp/v1` (shared public
  endpoint, not tenanted). Limited fallback URL:
  `https://sheetsmcp.googleapis.com/mcp/v1self`. Google documents the fallback
  for MCP hosts that cannot show form-elicitation approval prompts. It omits
  tools that always require approval; specific remaining calls can still
  require approval and do not work through a host without elicitation support.
- Add-server path: `speakeasy_add_server: custom-remote`; catalog lookup is
  absent. Render only **Hosted remotely**.
- Authentication Option: `oauth-client` → **User identity**.
- Probe outcome (`2026-12-18`): unauthenticated JSON-RPC `initialize` POSTs to
  both `/mcp/v1` and `/mcp/v1self`, with `Accept: application/json,
  text/event-stream`, returned HTTP 200 with results using protocol `2025-06-18`. The create form can therefore preselect
  **No identity**; the reader must select **User identity**.
- PRM:
  `https://sheetsmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1`
  and
  `https://sheetsmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1self`
  name issuer `https://accounts.google.com/` and advertise the four
  product-documented scopes plus full Drive access.
- Issuer metadata
  (`https://accounts.google.com/.well-known/oauth-authorization-server`):
  issuer `https://accounts.google.com`, authorization endpoint
  `https://accounts.google.com/o/oauth2/v2/auth`, token endpoint
  `https://oauth2.googleapis.com/token`, no `registration_endpoint`, and no
  `client_id_metadata_document_supported`. Discovery works, so the dashboard
  can match the Google Authorization Server; no custom-provider route is
  needed.
- Registration choice: **Manual** because the issuer advertises neither CIMD
  nor DCR. Creation with **User identity** leaves the server disabled until a
  credential is added under **Settings > Sign-in > Credentials** and the
  server is enabled under **Settings > General > Availability**.
- For a new credential, choose **Each person's own account** and **New from
  scratch**, then confirm the **Authorization Server** is
  `https://accounts.google.com` and, if shown, **Client type** is **Manual**.
- Credential fields: a recognizable **Name**, plus **Client ID** and **Client
  secret** from {#copy-oauth-credentials}; Google requires the secret even if
  the dashboard describes it as optional.
- Under **Scopes**, enter this value on one line:
  `https://www.googleapis.com/auth/drive.readonly https://www.googleapis.com/auth/drive.file https://www.googleapis.com/auth/spreadsheets.readonly https://www.googleapis.com/auth/spreadsheets`.
  Blank is not safe because the PRM also advertises full
  `https://www.googleapis.com/auth/drive`, which the consent screen does not
  configure.
- Redirect URI: credential setup does not display it;
  {#create-oauth-client} registers `{{ gram.oauth.callback_url }}`.
- First connection: use an account with access to the intended Sheets and
  Drive files. An External app in **Testing** also requires that account under
  **Test users**.
- Screenshot notes: **New remote MCP server** after **Verify connectivity**
  with **User identity** selected; **Settings > Sign-in > Credentials** with
  the Google Authorization Server, **Manual**, and credentials redacted.
- Further-reading URL:
  `https://developers.google.com/workspace/sheets/api/guides/configure-mcp-server`.

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use the **Hosted remotely** path with **User identity** selected at creation,
using the primary URL above. The server remains disabled while credential setup
is incomplete. If users need to edit shared sheets that might require approval,
use the limited `/mcp/v1self` fallback at creation instead. Actions that still
require approval do not work through Speakeasy because it cannot show Google's
form-elicitation prompt.

### Connect your credentials {#connect-speakeasy-credentials}

Under **Settings > Sign-in > Credentials**, keep a matching enabled credential
or add one with **Each person's own account**, **New from scratch**, the Google
Authorization Server, and **Manual** client type. Enter the client values and
explicit scopes above, then select **Add credential**. If the server remains
disabled, use **Settings > General > Availability** to select **Enabled**, then
save and continue if prompted.

## Open questions

None. The product-specific setup page supplies the four scopes used for the
manual override. The protected-resource metadata also advertises full Drive
access, so leaving **Scopes** blank would exceed that documented set.

## Provenance

Documentation-property sweep:

- `developers.google.com` — the Sheets-specific setup page and shared Workspace
  setup page establish the current generally available flow; OAuth consent,
  security, and release notes supply supporting facts.
- `docs.cloud.google.com` and `cloud.google.com` — authentication distinguishes
  Google Workspace from Google Cloud MCP IAM requirements; Service Usage,
  project, and IAM pages confirm current console labels.
- `support.google.com/cloud` — Google Auth Platform Audience and Data Access
  behavior was used.
- `support.google.com/a` redirects to `knowledge.workspace.google.com`; current
  Workspace app-access controls can independently restrict OAuth access but are
  not a universal setup step.
- `doctrine/speakeasy-setup.md` supplies Speakeasy labels and fixed anchors.

All public sources below were observed on `2026-12-18`:

- `https://developers.google.com/workspace/sheets/api/guides/configure-mcp-server`
  — generally available multi-user setup, APIs, OAuth consent values, scopes,
  AI-agent Web client creation, credentials, remote URL, and troubleshooting.
- `https://developers.google.com/workspace/guides/configure-mcp-servers` —
  generally available Workspace setup, hosted endpoints, enablement, OAuth, and
  the distinction between GA and Developer Preview servers.
- `https://developers.google.com/workspace/guides/mcp-elicitation` — the primary
  `/mcp/v1` endpoint, limited `/mcp/v1self` fallback, omitted approval-dependent
  tools, and the possibility that remaining calls can still require approval.
- `https://developers.google.com/workspace/guides/configure-oauth-consent` —
  consent wizard, audience, scopes, test users, and irreversibility.
- `https://developers.google.com/workspace/guides/configure-mcp-security` —
  required prompt/response screening and the documented Model Armor option.
- `https://developers.google.com/workspace/release-notes` — July 13 Developer
  Preview, October AI-agent client enforcement, November 24 general
  availability, and November 26 additional generally available Sheets tools.
- `https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers` —
  Google Workspace servers do not require **MCP Tool User**; manual Web-client
  fields and one-time client-secret handling.
- `https://cloud.google.com/service-usage/docs/enable-disable` — API Library,
  API search, **Enable**, resource selector, and required permission.
- `https://cloud.google.com/resource-manager/docs/creating-managing-projects`
  — project prerequisite, **Create project**, and project-creation permission.
- `https://docs.cloud.google.com/iam/docs/grant-role-console` — current IAM
  console labels; the Sheets-specific flow does not require this grant.
- `https://support.google.com/cloud/answer/15549945` — Audience, Testing cap,
  and seven-day expiry for the scopes used here.
- `https://support.google.com/cloud/answer/15549135` — **Data Access**,
  **Add or Remove Scopes**, manual scopes, and **Update**.
- `https://support.google.com/a/answer/7281227` — redirects to the current
  Workspace app-access controls, including **Manage App Access** and AI-agent
  user-review controls.

Endpoint observations revalidated on `2026-12-18` and recorded in `meta.yaml`
establish both MCP endpoints' `initialize` responses, protected-resource
metadata, and Google authorization server. `doctrine/speakeasy-setup.md` supplies the Custom remote and Manual
OAuth flow, and `doctrine/personas/it-admin.md` supplies browser-only
achievability requirements.
