---
research_version: 1
slug: google-drive
researched_at: 2026-12-18T02:35:00Z
---

# Google Drive — Research Dossier

## Server facts

- Current setup prerequisites: a Google Cloud project and an MCP host. The
  Speakeasy AI Control Plane is the MCP host in this guide.
- Selected remote URL: `https://drivemcp.googleapis.com/mcp/v1self`. The
  Speakeasy AI Control Plane does not support Google's form-mode elicitation,
  so this guide uses Google's fallback self-mode toolset. The MCP reference is
  the more specific endpoint and toolset authority than the supported-products
  table's generic `/mcp/v1` listing.
- Google documents `https://drivemcp.googleapis.com/mcp/v1` as the primary
  toolset for hosts that support form-mode elicitation for user approvals. The
  selected `/mcp/v1self` toolset retains `copy_file`, `create_file`,
  `download_file_content`, `get_file_metadata`, `get_file_permissions`,
  `get_shared_drive_metadata`, `list_file_revisions`, `list_recent_files`,
  `read_file_content`, `search_files`, `trash_file`, and `update_file`, but
  omits approval-dependent capabilities.
- Transport: `streamable-http`. Google labels it **HTTP**; its MCP reference
  shows JSON-RPC over HTTPS with `application/json, text/event-stream`.
- Google warns that some Google Workspace MCP tools are still rolling out and
  might be temporarily unavailable. The supported-products table has no launch
  stage qualifier for Drive.
- Enable both **Google Drive API** (`drive.googleapis.com`) and **Google Drive
  MCP API** (`drivemcp.googleapis.com`) in the same Google Cloud project from
  **APIs & Services** > **API Library**.
- Authentication: OAuth 2.0 with a manually registered Web application
  client. Google remote MCP servers do not support Dynamic Client
  Registration. Live authorization-server metadata has no
  `registration_endpoint`.
- Required OAuth scopes:
  - `https://www.googleapis.com/auth/drive.readonly`
  - `https://www.googleapis.com/auth/drive.file`
- The first scope is a restricted, high-risk Drive scope. The second is
  non-sensitive and grants per-file create/write access. Both are required by
  Google's Drive MCP setup guide.
- Drive access remains bounded by the connecting user's existing Drive
  permissions, Workspace governance, and MCP file-eligibility checks. Drive
  must be enabled for the user's organization, and the user needs at least
  reader access. IRM controls that prevent download, copy, or print—including
  DLP-enforced IRM—make an item ineligible. Context-Aware Access can make an
  item ineligible when `capabilities.canDownload` is blocked or client context
  is missing. Client-side-encrypted, spam, and malware items are also
  ineligible. Folder and shortcut metadata can be eligible, but nested and
  target files are checked independently. Single-item operations return an
  eligibility error; search and list operations silently omit ineligible
  items.
- If Workspace restricts high-risk Drive scopes, a Service Settings
  administrator must approve the generated OAuth client under **Security** >
  **Access and data control** > **API controls**.
- Google Auth platform audiences are **Internal**, **External**, and
  **Personal**. Personal is an irreversible single-account choice; shared
  deployments use Internal for one Workspace organization or External for
  users outside it. An External OAuth app in **Testing** supports at most 100
  test users, and their authorizations expire after seven days. Durable
  External use of `drive.readonly` can require restricted-scope verification
  and, when data is transmitted through servers, a security assessment.
  Internal-only use does not require Google's external-app review.
- Direct observations at `2026-12-18T02:40:50Z`:
  - An unauthenticated GET to
    `https://drivemcp.googleapis.com/mcp/v1self` returned HTTP 405, confirming
    that the endpoint route exists.
  - `https://drivemcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1self`
    returned HTTP 200 and identified the protected resource and required Drive
    scopes.
- Google's authorization-server metadata was last observed separately at
  `2026-09-30T21:25:45Z`; it advertised no registration endpoint.

## Credential flow

A Google Cloud project administrator enables both APIs, configures the Google
Auth platform, and creates one OAuth 2.0 **Web application** client. Enabling
APIs requires `serviceusage.services.enable`, normally through **Service Usage
Admin** or equivalent permissions.

Google generates:

| Value | Origin |
| --- | --- |
| OAuth client ID | **OAuth 2.0 client created** in {#copy-client-credentials} |
| OAuth client secret | **Client secrets** in the same dialog; copyable once |
| OAuth scopes | The two Drive scopes listed in Server facts |

Paste `{{ gram.oauth.callback_url }}` directly into **Authorized redirect
URIs** in {#create-oauth-client}. The Control Plane's **Identity** section
does not display the redirect URI, so this registration is the only callback
check.

Each user who connects must have access to eligible Drive files, permission
under Workspace app-access policy, and—when the audience is External and
Testing—membership in **Test users**.

## Console walkthrough

Sign in at `https://console.cloud.google.com` and select the project that will
own the APIs and OAuth client.

### Enable the Google Drive API {#enable-drive-api}

- Open **APIs & Services** > **API Library** in the selected project.
- Search for and select **Google Drive API**, then click **Enable**. If already
  enabled, no action is needed.
- Screenshot note: **Google Drive API** with **Enable**, or its enabled state.
- Transition: return to **API Library** for the separate MCP API.

### Enable the Google Drive MCP API {#enable-drive-mcp-api}

- In **APIs & Services** > **API Library**, search for and select **Google
  Drive MCP API**.
- Click **Enable**. If already enabled, no action is needed.
- Screenshot note: **Google Drive MCP API** with **Enable**, or its enabled
  state.
- Transition: open the Google Auth platform.

### Configure the OAuth consent screen {#configure-oauth-consent}

- Warning: Google says the consent screen cannot be removed after it is
  configured.
- Open `https://console.cloud.google.com/auth/branding`. If the page says
  **Google Auth platform not configured yet**, click **Get Started**.
- First-time wizard:
  1. Under **App Information**, enter `Drive MCP Server` in **App name**,
     select an approved **User support email**, and click **Next**.
  2. Under **Audience**, select **Internal** when all connecting users belong
     to the project's Workspace organization; otherwise select **External**.
     Google also offers **Personal**, an irreversible single-account option,
     but use Internal or External for a shared deployment. Click **Next**.
  3. Under **Contact Information**, enter an approved **Email address** and
     click **Next**.
  4. Under **Finish**, review the Google API Services User Data Policy. With
     organizational approval, select **I agree to the Google API Services:
     User Data Policy**, click **Continue**, and click **Create**.
- For an existing configuration, use **Branding**, **Audience**, and
  **Data Access** directly.
- Open **Data Access** > **Add or Remove Scopes**. Under **Manually add
  scopes**, paste both required Drive scopes. Click **Add to Table**,
  **Update**, then **Save**.
- For an External app in **Testing**, open **Audience**. Under **Test users**,
  click **Add users**, enter all connecting-user emails, and click **Save**.
  Warn that Testing authorizations expire after seven days.
- Screenshot note: **Data Access** with both Drive scopes selected.
- Transition: create the OAuth client.

### Create the OAuth client {#create-oauth-client}

- Open `https://console.cloud.google.com/auth/clients/create`.
- Set **Application type** to **Web application**.
- In **Name**, enter a recognizable name such as
  `Speakeasy AI Control Plane`.
- Under **Authorized redirect URIs**, click **+ Add URI** and paste
  `{{ gram.oauth.callback_url }}`.
- Do not add **Authorized JavaScript origins**; Google's Drive MCP procedure
  requires only the redirect URI for this server-side flow.
- Select **Use this client for an AI-powered agent** before clicking **Create**.
  The Drive-specific setup page requires this selection. The generic
  credentials page describes it as optional and says it cannot be changed
  later; the Drive-specific requirement controls here. See [Manage OAuth
  Clients: Configure OAuth Clients for AI Agents](https://support.google.com/cloud/answer/15549257#agentic-client)
  (observed 2026-12-10).
- Warning before **Create**: prepare an approved secret store because the next
  dialog permits the secret to be copied only once.
- Click **Create**.
- Screenshot note: **Create client** with the Web application type and
  redirect URI populated.

### Copy the client credentials {#copy-client-credentials}

- In **OAuth 2.0 client created**, copy **Client ID**.
- Under **Client secrets**, copy **Client secret** and store it as a password.
  The generic Web application credentials page says client secrets are not
  used for Web applications, but the Drive-specific MCP setup requires both
  Client ID and Client secret; the Drive-specific instruction controls.
- Keep both values for {#connect-speakeasy-credentials}.
- Screenshot exception: do not capture live credentials.
- Recovery: Google says to delete and recreate a lost secret, but the fetched
  pages do not name the current recovery buttons.
- Transition: if Workspace policy restricts high-risk Drive scopes, complete
  the conditional step below; otherwise provider setup is complete.

### Permit the OAuth app under Workspace policy if required {#permit-workspace-app}

- This step is conditional on Workspace app-access restrictions.
- Sign in at `https://admin.google.com` as a **Service Settings
  administrator**.
- Go to **Security** > **Access and data control** > **API controls**.
- Click **Manage App Access**. Under **Configured apps**, click **Configure
  new app**.
- Enter the Client ID, click **Search**, and select the matching result.
- Under **Scope**, keep the top-level organization selected or use **Select
  org units** > **Include organizations** to select covered units. Click
  **Continue**.
- Under **Access to Google data**, have the application or cloud security
  owner choose the approved setting. **Trusted** permits all requested
  services; **Specific Google data** limits access to selected scopes;
  **Limited** cannot permit restricted `drive.readonly`.
- Click **Continue**, review the setting, and click **Finish**.
- Screenshot note: the review screen with client identity, covered units, and
  approved access setting, without credential values.

## Speakeasy setup

Transcluded from `doctrine/speakeasy-setup.md` (gram `main` `68b3f78`),
re-rendered at `2026-09-30T21:25:45Z`. The fixed anchors are carried verbatim. This replaces
the retired **Authentication** / **Attach Remote Identity Provider** flow.

Per-guide values:

- Remote URL: `https://drivemcp.googleapis.com/mcp/v1self` (shared public endpoint, not tenanted).
- Add-server path: Custom remote only (**Hosted remotely**). Operator notes record catalog queries `google-drive` and `google drive` as
  absent.
- Authentication Option: `oauth-client` (OAuth) → **User Identity**. Client
  ID and Client secret come from {#copy-client-credentials}.
- Endpoint observation (`2026-12-18T02:40:50Z`): an unauthenticated GET to
  `/mcp/v1self` returned HTTP 405, confirming that the endpoint route exists.
  In the create form, the reader must select **User Identity** rather than
  leaving **No Identity** selected.
- PRM: `https://drivemcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1self`
  returned HTTP 200 at `2026-12-18T02:40:50Z` and identified the protected
  resource and required Drive scopes. The provider picker uses Google
  (`https://accounts.google.com/`) or badges it **Will be created**.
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
- PRM `scopes_supported`: `https://www.googleapis.com/auth/drive`, `https://www.googleapis.com/auth/drive.readonly`, `https://www.googleapis.com/auth/drive.file`. This is
  broader than the consent-screen configuration (full `drive`), so **Scope**
  must not be left blank.
- Scope string for **Advanced > Scope** (space-separated, one line):
  `https://www.googleapis.com/auth/drive.readonly https://www.googleapis.com/auth/drive.file`
- Further-reading URL: the provider's MCP setup page listed in Provenance.

### Add the server in Speakeasy {#add-server-in-speakeasy}

Under **MCP Gateway**, select **MCP**, click **Add new**, and choose **Hosted
remotely**. On **New remote MCP server**, paste `https://drivemcp.googleapis.com/mcp/v1self` into **MCP server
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

On first use, Google's browser authorization prompt appears. For an External
app in **Testing**, the account must be listed under **Test users**.

Screenshot note: **Settings > Identity** with **User Identity**, the Google
provider, and **Manual** selected; values redacted.

## Open questions

- Google's public pages do not name the current client-secret recovery
  buttons.
- Workspace Console Help names **Specific Google data** but does not publish
  the deeper scope-selection control labels.
- Public docs cannot determine a particular External app's restricted-scope
  verification and security-assessment outcome.

## Provenance

Documentation-property sweep:

- `developers.google.com`: Drive MCP setup/reference, Drive scopes and file
  eligibility, OAuth consent, credentials, and token lifetime. Drawn from.
  Root `/llms.txt` returned 404.
- `docs.cloud.google.com`: supported products, MCP authentication/management,
  and Service Usage procedures. Drawn from.
- `support.google.com/cloud`: Auth platform Audience and Data Access. Drawn
  from.
- `support.google.com/a`: Workspace API controls and high-risk Drive scopes.
  Drawn from.
- Google Codelabs and Google Cloud Blog: swept, not drawn from; current
  product docs were preferred.

Re-observed at `2026-12-18T02:35:00Z`:

- `https://developers.google.com/workspace/drive/api/guides/configure-mcp-server`
  — current project and MCP-host prerequisites, API Library enablement, scopes,
  endpoint, client credentials, and required AI-powered-agent selection.
- `https://developers.google.com/workspace/drive/api/reference/mcp` — primary
  and fallback endpoint semantics, HTTP request shape, toolsets, and rollout
  warning.
- `https://developers.google.com/workspace/drive/api/guides/api-specific-auth`
  — Drive scope descriptions, classifications, and assessment rules.
- `https://developers.google.com/workspace/drive/api/guides/drive-mcp-server-file-eligibility`
  — Drive availability, access and policy checks, and ineligible-item behavior.
- `https://developers.google.com/workspace/guides/configure-oauth-consent` —
  consent wizard and test users.
- `https://developers.google.com/workspace/guides/create-credentials#oauth-client-id`
  — generic Web application controls and client-secret contradiction.
- `https://developers.google.com/identity/protocols/oauth2#expiration` —
  Testing refresh-token expiry.
- `https://docs.cloud.google.com/mcp/supported-products` — Drive endpoint with
  no launch-stage qualifier.
- `https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers` — DCR,
  client secret, and recovery guidance.
- `https://docs.cloud.google.com/mcp/manage-mcp-servers` — Google Cloud MCP
  role scope; its `roles/mcp.toolUser` guidance does not apply to Workspace
  Drive.
- `https://docs.cloud.google.com/service-usage/docs/enable-disable` — service
  enablement and required permissions.
- `https://support.google.com/cloud/answer/15549945` — Internal, External, and
  Personal audiences and External Testing.
- `https://support.google.com/cloud/answer/15549135` — Data Access controls.
- `https://support.google.com/a/answer/7281227` — Workspace API controls.

The `/mcp/v1self` endpoint and its path-specific protected-resource metadata
were observed at `2026-12-18T02:40:50Z`. Previously observed sources not
rechecked in this refresh retain their dates in `meta.yaml`: Google
authorization-server metadata and canonical Speakeasy setup doctrine. The
AI-powered-agent client documentation was observed at `2026-12-10T18:21:24Z`.
