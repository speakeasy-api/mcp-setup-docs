---
research_version: 1
slug: google-slides
researched_at: 2026-12-16T23:42:27Z
---

# Google Slides — Research Dossier

## Server facts

- Remote URL: `https://slidesmcp.googleapis.com/mcp/v1`.
- Transport: `streamable-http`. Google labels it **HTTP**. A direct MCP
  `initialize` request over HTTPS POST (with
  `Accept: application/json, text/event-stream`) returned HTTP 200
  unauthenticated and protocol version `2025-06-18` on
  `2026-09-30T21:25:42Z`.
- Launch stage: Generally Available. Google's November 24, 2026 release
  notes announce general availability and say rollout can take up to 10 days.
  The current Slides setup page no longer requires membership in the Google
  Workspace Developer Preview Program.
- Enable **Google Slides API** (`slides.googleapis.com`) and
  **Google Slides MCP API** (`slidesmcp.googleapis.com`) in one Google Cloud
  project.
- Authentication Option: OAuth 2.0 using a manually registered
  **Web application** client, **Client ID**, and **Client secret**. Google
  remote MCP servers do not support Dynamic Client Registration or OAuth
  Client ID Metadata Documents.
- Each connecting principal needs access to the intended presentations. The
  current Google MCP authentication guide explicitly says non-Google Cloud MCP
  servers do not require **MCP Tool User** (`roles/mcp.toolUser`).
- Google's Slides setup page requires these scopes:
  - `https://www.googleapis.com/auth/drive.readonly`
  - `https://www.googleapis.com/auth/drive.file`
  - `https://www.googleapis.com/auth/presentations.readonly`
  - `https://www.googleapis.com/auth/presentations`
- Protected-resource metadata is published at
  `https://slidesmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1`
  and names `https://accounts.google.com/` as the authorization server.
  Speakeasy can discover OAuth endpoints, but registration remains manual.
- The Slides scope inventory classifies `drive.file` as non-sensitive, both
  presentation scopes as sensitive, and `drive.readonly` as restricted.
  Workspace API controls classify `drive.readonly` and both presentation
  scopes as high-risk.
- An **External** app in **Testing** permits up to 100 listed test users, and
  each authorization expires seven days after consent. **Internal** is
  available only to projects associated with a Google Cloud organization and
  limits authorization to organization members.
- Google requires Workspace MCP applications to screen prompts and responses
  for malicious content or prompt injection. Model Armor or another documented
  organizational solution can satisfy this requirement.
- No Google Slides MCP-specific paid plan or license gate is documented.
- The Speakeasy MCP Catalog lookup was **absent** for `google-slides` and
  `google slides` (re-checked `2026-09-30` with `Google Slides` and
  `slides`; no Google Slides entry). `meta.yaml` sets
  `speakeasy_add_server: custom-remote`. Render only the **Hosted remotely**
  path; the shared URL is not tenanted.

## Credential flow

An administrator uses one Google Cloud project for API enablement, the OAuth
consent screen, and the OAuth client. They need permission to enable services,
configure Google Auth platform, and create OAuth credentials.

Create a **Web application** OAuth client. Enter
`{{ gram.oauth.callback_url }}` directly under **Authorized redirect URIs**.

| Speakeasy field | Google origin |
| --- | --- |
| Client ID | **OAuth 2.0 client created** in {#copy-oauth-credentials} |
| Client Secret | **Client secrets** in {#copy-oauth-credentials}; copyable once |
| Scopes | The four scopes configured in {#configure-oauth-consent}, space-separated on one line under **Scopes** |

The Speakeasy credential form does not display the redirect URI, so
{#create-oauth-client} carries the callback check by entering
`{{ gram.oauth.callback_url }}` directly. Each connecting user then authorizes
with the Google Account whose Slides permissions should apply.

## Console walkthrough

### Enable the Google Slides APIs {#enable-google-slides-apis}

- Open **APIs & Services** > **API Library**.
- In **Search for APIs & Services**, search for `Google Slides API`, open it,
  and click **Enable**.
- Return to **API Library**, search for `Google Slides MCP API`, open it, and
  click **Enable**.
- The administrator needs `serviceusage.services.enable`, normally through
  **Service Usage Admin** or **Owner**.
- Values entered: the two API names. Values copied: none.
- Screenshot note: **Google Slides MCP API** showing its enabled state.

### Configure the OAuth consent screen {#configure-oauth-consent}

- Warning: Google says the OAuth consent screen cannot be removed after
  configuration. Obtain approved support and contact addresses first.
- Open **Google Auth platform** > **Branding**. If the page says
  **Google Auth Platform not configured yet**, click **Get Started**.
- In the first-time wizard:
  1. Under **App Information**, enter `Slides MCP Server` in **App name**,
     choose an approved **User support email**, and click **Next**.
  2. Under **Audience**, select **Internal** when all connecting users belong
     to the project's Workspace organization; otherwise select **External**.
     Click **Next**.
  3. Under **Contact Information**, enter an approved monitored
     **Email address**, then click **Next**.
  4. Under **Finish**, review the Google API Services User Data Policy. With
     organizational approval, select **I agree to the Google API Services: User
     Data Policy**, click **Continue**, and click **Create**.
- If Google Auth platform was already configured, retain its approved
  **Branding** and **Audience** and continue to **Data Access**.
- Open **Data Access**, then click **Add or Remove Scopes**.
- Under **Manually add scopes**, paste all four scope URLs from Server facts.
  Click **Add to Table**, **Update**, and **Save**.
- For an External app in **Testing**, open **Audience**. Under **Test users**,
  click **Add users**, enter every connecting user's email, and click **Save**.
- Next, open **Google Auth platform** > **Clients**.
- Values entered: app and contact information, audience, four scopes, and
  applicable test-user emails. Values copied: none.
- Screenshot note: **Data Access** with all four scopes selected.
- Recovery: after a Testing authorization expires, the account remains a test
  user but must complete browser authorization again.

### Create the OAuth client {#create-oauth-client}

- Open **Google Auth platform** > **Clients**, then click **Create client**.
- Set **Application type** to **Web application**.
- In **Name**, enter a recognizable name such as
  `Speakeasy AI Control Plane`.
- Under **Authorized redirect URIs**, click **+ Add URI** and enter
  `{{ gram.oauth.callback_url }}` in **URIs**. Do not add an
  **Authorized JavaScript origins** value.
- Select **Use this client for an AI-powered agent** before clicking **Create**. See [Manage OAuth Clients: Configure OAuth Clients for AI Agents](https://support.google.com/cloud/answer/15549257#agentic-client) (observed 2026-12-10).
- Warning: prepare an approved secret store before clicking **Create**. The
  next dialog permits the client secret to be copied only once.
- Click **Create**. This opens **OAuth 2.0 client created**.
- Values entered: application type, name, and callback URL.
- Screenshot note: **Create client** with **Web application** and the callback
  template under **Authorized redirect URIs**.

### Copy the OAuth credentials {#copy-oauth-credentials}

- In **OAuth 2.0 client created**, copy **Client ID** to the approved secret
  store.
- Under **Client secrets**, copy **Client secret** to the same store.
- If Workspace API controls restrict high-risk Drive and Slides scopes or
  block unconfigured apps, continue to {#allow-workspace-oauth-client}.
  Otherwise continue to {#add-server-in-speakeasy}.
- Values copied: Client ID and Client Secret to the matching Speakeasy fields.
- Screenshot exception: do not capture a dialog containing a one-time secret.
- Recovery: if the secret is missed, delete it and create a new one before
  continuing.

### Allow the OAuth client in restricted organizations {#allow-workspace-oauth-client}

Use this step only when Workspace API controls restrict high-risk Drive and
Slides scopes or block unconfigured apps.

- Sign in at `https://admin.google.com` with **Service Settings administrator**
  access. Open **Security** > **Access and data control** > **API controls**.
- Click **Manage App Access**. Under **Configured apps**, click
  **Configure new app**.
- Enter the Client ID from {#copy-oauth-credentials}, click **Search**, and
  select the matching app.
- Select the organizational units whose users will connect and click
  **Continue**.
- Choose the approved access: **Trusted**, or **Specific Google data** with the
  four Slides MCP scopes and any required Google sign-in scopes.
- Click **Continue**, review the settings, and click **Finish**. Changes can
  take up to 24 hours, though they usually apply sooner.
- Continue to {#add-server-in-speakeasy}.
- Screenshot note: the access review with the Client ID redacted.

## Speakeasy setup

Transcluded from `doctrine/speakeasy-setup.md` (product source
`speakeasy-api/gram`, `client/dashboard`, `main` @ `68b3f78`), observed
`2026-09-30T21:25:42Z`. Fixed anchors are carried verbatim.

Per-guide values:

- Remote URL: `https://slidesmcp.googleapis.com/mcp/v1` (not tenanted).
- Add-server path: `speakeasy_add_server: custom-remote`; catalog lookup
  absent. Render only **Hosted remotely**.
- Authentication Option: `oauth-client` → **User Identity**.
- Probe outcome: `initialize` POST returned **200 unauthenticated**, so the
  create form preselects **No Identity**; the reader must select
  **User Identity**.
- PRM: `https://slidesmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1`
  names issuer `https://accounts.google.com/` and advertises
  `drive.readonly`, `presentations.readonly`, `drive`, `drive.file`,
  `presentations`.
- Issuer metadata (`https://accounts.google.com/.well-known/oauth-authorization-server`):
  issuer `https://accounts.google.com`, authorization endpoint
  `https://accounts.google.com/o/oauth2/v2/auth`, token endpoint
  `https://oauth2.googleapis.com/token`, no `registration_endpoint`, no
  `client_id_metadata_document_supported`. Discovery works, so the provider
  picker can preselect or create the Google provider; no custom provider
  route is needed.
- Registration choice: **Manual** (neither CIMD nor DCR advertised).
  Creation with **User Identity** leaves the server **Disabled** until a
  credential is added under **Settings > Sign-in > Credentials** and the
  server is enabled under **Settings > General > Availability**.
- For a new credential, choose **Each person's own account** and **New from
  scratch**, then confirm the **Authorization Server** is
  `https://accounts.google.com` and the **Client type** is **Manual**.
- Credential fields: **Client ID** and **Client secret** from
  {#copy-oauth-credentials}; Google requires the secret despite the
  "Optional" placeholder.
- Under **Scopes**, enter this value on one line:
  `https://www.googleapis.com/auth/drive.readonly https://www.googleapis.com/auth/drive.file https://www.googleapis.com/auth/presentations.readonly https://www.googleapis.com/auth/presentations`.
  Blank is not safe: the PRM also advertises full
  `https://www.googleapis.com/auth/drive`, which the consent screen does not
  configure.
- Redirect URI: not displayed during credential setup; {#create-oauth-client}
  registers `{{ gram.oauth.callback_url }}`.
- First connection: an account with access to the presentations; an External
  app in **Testing** also needs the account under **Test users**.
- Screenshot notes: **New remote MCP server** after **Verify connectivity**
  with **User Identity** selected; **Settings > Sign-in > Credentials** with
  the Google Authorization Server, **Manual**, and credentials redacted.
- Further-reading URL:
  `https://developers.google.com/workspace/slides/api/guides/configure-mcp-server`.

### Add the server in Speakeasy {#add-server-in-speakeasy}

Hosted remotely path with **User Identity** selected at creation, per the
values above.

### Connect your credentials {#connect-speakeasy-credentials}

Under **Settings > Sign-in > Credentials**, keep a matching enabled credential
or add one with **Each person's own account**, **New from scratch**, the Google
Authorization Server, and **Manual** client type. Enter the values above and
select **Add credential**. If the server remains disabled, use **Settings >
General > Availability** to select **Enabled**, then save and confirm.

## Open questions

- The product-specific setup page requires four scopes, while live
  protected-resource metadata advertises those four plus the broader
  `https://www.googleapis.com/auth/drive` scope. This Dossier follows the
  explicit setup page for the manual override. Public documentation does not
  explain the additional discovered scope.

## Provenance

Documentation-property sweep:

- `developers.google.com` — primary Workspace developer property; Slides MCP
  setup, shared MCP setup, OAuth, scopes, security, and release notes were
  used. `/llms.txt` returned 404.
- `docs.cloud.google.com` and `cloud.google.com` — MCP authentication, Service
  Usage, and IAM documentation were used.
- `support.google.com/cloud` — Auth platform Audience and Data Access behavior
  was used.
- `support.google.com/a` — Workspace API controls and high-risk scope policy
  were used.
- Google Codelabs was swept but not used because its application-development
  flow is not the browser-only first-connection path.
- `doctrine/speakeasy-setup.md` supplies Speakeasy labels and fixed anchors.

All sources were observed at `2026-07-29T21:55:52Z`:

- `https://developers.google.com/workspace/slides/api/guides/configure-mcp-server`
  — endpoint, transport, APIs, OAuth, consent, scopes, client creation,
  security warning, and further-reading URL.
- `https://developers.google.com/workspace/guides/configure-mcp-servers` —
  corroborating Workspace endpoint, enablement, scopes, and OAuth flow.
- `https://developers.google.com/workspace/guides/configure-oauth-consent` —
  consent wizard, audience, scopes, test users, and irreversibility.
- `https://developers.google.com/workspace/slides/api/scopes` — scope
  descriptions and classifications.
- `https://developers.google.com/workspace/guides/configure-mcp-security` —
  prompt and response screening requirement.
- `https://developers.google.com/workspace/release-notes` — July 13, 2026
  Developer Preview announcement.
- `https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers` —
  MCP Tool User, manual registration, one-time secret, and no DCR.
- `https://cloud.google.com/service-usage/docs/enable-disable` — API Library
  labels and required permission.
- `https://docs.cloud.google.com/iam/docs/grant-role-console` — IAM grant
  labels and required Project IAM Admin role.
- `https://support.google.com/cloud/answer/15549945` — audience, Testing cap,
  and seven-day expiry.
- `https://support.google.com/cloud/answer/15549135` — Data Access controls.
- `https://support.google.com/a/answer/7281227?hl=en` — Workspace app controls,
  high-risk scopes, and allowlisting labels.

- `doctrine/personas/it-admin.md` — browser-only achievability requirements.

Re-observed at `2026-09-30T21:25:42Z`:

- `https://developers.google.com/workspace/slides/api/guides/configure-mcp-server`
  — Developer Preview Program membership prerequisite; endpoint, scopes, and
  Web application client unchanged.
- `https://developers.google.com/workspace/preview` — program terms,
  application button, Google Groups requirement, and couple-of-days timing.
- `https://slidesmcp.googleapis.com/mcp/v1` — MCP `initialize` returned HTTP
  200 unauthenticated with protocol version `2025-06-18`.
- `https://slidesmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1`
  — authorization server `https://accounts.google.com/`, resource URL, and
  five advertised scopes including full `drive`.
- `https://accounts.google.com/.well-known/oauth-authorization-server` —
  authorization/token endpoints; no registration endpoint and no CIMD.
- Speakeasy MCP Catalog search (`Google Slides`, `slides`) — no Google Slides
  entry.
- `doctrine/speakeasy-setup.md` (gram `68b3f78`) — Hosted remotely, Identity
  section, Manual registration, and Server Availability.

Re-observed at `2026-12-16T23:42:27Z`:

- `https://developers.google.com/workspace/slides/api/guides/configure-mcp-server`
  — the server is now generally available; Developer Preview enrollment and
  the MCP Tool User grant are no longer part of setup. APIs, OAuth consent,
  four scopes, agentic Web client, and `/mcp/v1` remain applicable.
- `https://developers.google.com/workspace/guides/configure-mcp-servers` —
  Slides is listed among the generally available Workspace MCP servers; the
  multi-user setup still uses API enablement, OAuth consent, and a Web client.
- `https://developers.google.com/workspace/guides/configure-oauth-consent` —
  audience, test-user, and Data Access guidance remains applicable.
- `https://developers.google.com/workspace/slides/api/scopes` — the four scope
  classifications used by this guide are unchanged.
- `https://developers.google.com/workspace/guides/configure-mcp-security` —
  prompt and response screening guidance remains applicable.
- `https://developers.google.com/workspace/release-notes` — the November 24,
  2026 entry announces general availability and the `/mcp/v1self` fallback.
- `https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers` —
  manual Web client registration and one-time secret guidance remains; it now
  explicitly says non-Google Cloud MCP servers don't require MCP Tool User.
- `https://cloud.google.com/service-usage/docs/enable-disable` — API Library
  enablement labels and permissions remain applicable.
- `https://docs.cloud.google.com/iam/docs/grant-role-console` — rechecked, but
  no longer used because the Slides setup no longer requires an IAM role grant.
- `https://support.google.com/cloud/answer/15549945` — Internal, External,
  Testing, test-user cap, and authorization-expiry guidance is unchanged.
- `https://support.google.com/cloud/answer/15549135` — Data Access labels and
  manual scope entry remain applicable.
- `https://support.google.com/a/answer/7281227?hl=en` — Admin console path,
  app-access settings, high-risk scope list, and propagation timing remain
  applicable.
