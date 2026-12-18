---
research_version: 1
slug: google-drive-speakeasy-hosted
researched_at: 2026-12-17T23:25:35Z
---

# Google Drive (Speakeasy-hosted) — Research Dossier

## Server facts

- **Remote URL:** `https://catalog.speakeasy.com/drive/mcp`.
- **Transport:** Streamable HTTP.
- **Server:** Speakeasy's hosted Google Drive MCP server, catalogue key `com.speakeasy/google-drive`. It searches and reads Google Drive files. It is distinct from Google's Developer Preview MCP server at `https://drivemcp.googleapis.com/mcp/v1`, which the `google-drive` guide documents.
- **Authentication:** delegated Google OAuth 2.0 with a manually registered Web application client. Each person signs in with their own Google account, so Drive sharing and Google Workspace policy continue to determine the files they can access.
- **Google API:** enable the Google Drive API (`drive.googleapis.com`) in the project that owns the OAuth client.
- **OAuth scopes:**
  - `https://www.googleapis.com/auth/drive.readonly` is the default. Google classifies it as restricted. It permits viewing and downloading Drive files and covers the hosted server's search and read tools.
  - `https://www.googleapis.com/auth/drive.file` is required for tools that create or copy files. It grants access only to files the app creates or that a user shares with the app.
  - `https://www.googleapis.com/auth/drive` is required for tools that update, share, or trash arbitrary files the person can access. Google classifies this broad all-files scope as restricted.
  - The scope configured in Speakeasy is requested on every authorization. Signing in again cannot grant a missing write permission until an administrator adds the corresponding scope to both the Google consent screen and the Speakeasy credential.
- **Audience:** choose **Internal** for people in the Google Cloud project's organization, or **External** for other Google accounts. An External app in **Testing** supports at most 100 test users. For scopes beyond basic identity, Testing authorizations generally expire after seven days.
- **Restricted-scope review:** Google may require verification and a security assessment before an External app using restricted scopes is placed in production. Internal-only apps do not require Google's external-app review.
- GRW-662 states that `catalog.speakeasy.com` is reachable only on Speakeasy's network. Failure to resolve it from a public network is therefore not evidence that the endpoint is unavailable.

## Credential flow

A Google Cloud administrator enables the Drive API, configures the Google Auth platform, adds the read-only Drive scope, and creates an OAuth 2.0 **Web application** client. This default enables search and read only. If the organization approves write tools, the administrator also adds `drive.file` for create/copy or the broader `drive` scope for updating, sharing, or trashing arbitrary files.

Google generates:

| Value | Origin |
| --- | --- |
| Client ID | **OAuth client created** dialog in {#create-oauth-client} |
| Client secret | **OAuth client created** dialog in {#create-oauth-client} |
| Scope | `https://www.googleapis.com/auth/drive.readonly` |

Paste `{{ gram.oauth.callback_url }}` into **Authorized redirect URIs** while creating the Web application client. Google requires an exact redirect URI match. Each person then authorizes the connection with their own Google account.

## Console walkthrough

Sign in at `https://console.cloud.google.com` and select the project that will own the Drive API and OAuth client. Creating a new project is optional; Google documents **Menu > IAM & Admin > Create a Project** when separation from an existing project is needed.

### Enable the Google Drive API {#enable-drive-api}

Open **Menu > APIs & Services > Library**, select **Google Workspace > Google Drive API**, and click **Enable**. The direct enablement flow is `https://console.cloud.google.com/flows/enableapi?apiid=drive.googleapis.com`.

### Configure the OAuth consent screen {#configure-oauth-consent}

Open **Menu > Google Auth platform > Branding**. If **Google Auth platform not configured yet** appears, click **Get Started**. Under **App Information**, enter an **App name** and choose a **User support email**, then use **Next**. Under **Audience**, choose **Internal** or **External**, then use **Next**. Under **Contact Information**, enter an email, use **Next**, select **I agree to the Google API Services: User Data Policy**, click **Continue**, and click **Create**.

For an External app in Testing, open **Audience > Test users**, click **Add users**, add every Google account that will test the connection, and click **Save**.

Open **Data Access**, click **Add or Remove Scopes**, and add `https://www.googleapis.com/auth/drive.readonly`; use **Manually add scopes** if it is not listed. This default enables search and read only. If the application and security owners approve write tools, also add `https://www.googleapis.com/auth/drive.file` for create/copy, or `https://www.googleapis.com/auth/drive` for updating, sharing, or trashing arbitrary files. Click **Update**, then **Save**. The `drive.readonly` and `drive` scopes are restricted, so the owners must decide whether to keep the app Internal or Testing, or complete Google's production verification requirements.

### Create the OAuth client {#create-oauth-client}

Open **Menu > Google Auth platform > Clients**, click **Create Client**, choose **Web application**, and enter a recognizable **Name**. Under **Authorized redirect URIs**, click **Add URI** and enter `{{ gram.oauth.callback_url }}` exactly. Prepare an approved secret store before clicking **Create**: the **OAuth client created** dialog displays the client secret only once. Copy the client ID and client secret from that dialog. If the one-time secret is lost, delete the affected OAuth client and create a replacement with the same callback URL.

Google says redirect URI changes can take from five minutes to several hours to propagate.

### Allow the app in Google Workspace when required {#allow-workspace-app}

If Google Workspace API controls block restricted scopes or unconfigured apps, a Service Settings administrator opens `admin.google.com`, then **Security > Access and data control > API controls > Manage App Access**. Click **Configure new app**, enter the OAuth client ID, click **Search**, select the matching app and organizational units, and use **Continue**. Choose the access approved by the security owner, click **Continue**, review the settings, and click **Finish**.

## Speakeasy setup

Use the canonical catalogue and manual OAuth flow from `doctrine/speakeasy-setup.md`:

- Choose **From the catalog**, search for Google Drive, and add the Speakeasy-hosted entry whose endpoint is `https://catalog.speakeasy.com/drive/mcp`.
- Choose **User identity** when it is offered.
- Create or enable a credential for `https://accounts.google.com`, with **Each person's own account** and manual client registration.
- Enter the Google client ID and client secret.
- Enter `https://www.googleapis.com/auth/drive.readonly` under **Scopes** for read-only access. If approved write tools are needed, append the matching `drive.file` or `drive` scope configured on the Google consent screen. Do not leave the field blank.
- Enable the server under **Settings > General > Availability** if it remains disabled.
- At first connection, have each person complete Google's browser authorization with an account that can access the intended files.

## Research limitations

- The endpoint was not reachable from the research environment. GRW-662 explains that it is available only on Speakeasy's network, so no endpoint-health conclusion was drawn and its OAuth challenge could not be observed in this run.
- The catalogue entry does not publish a tool inventory. The guide therefore tells readers to choose a search or read tool from the runtime list instead of inventing a tool name.
- The read-only default and optional write-scope mapping were confirmed against the hosted server during PR #340 review. The hosted server's private implementation is not otherwise a public evidence source.

## Operator decisions

- Use `google-drive-speakeasy-hosted` rather than `google-drive`: the existing slug documents Google's different MCP server and endpoint.
- Use a manual Google OAuth client and delegated user identity so each person's existing Drive permissions remain the authorization boundary.
- Default to `drive.readonly`, the least-privilege Google scope that supports searching and reading across files available to the user. Administrators explicitly opt into `drive.file` or `drive` only when approved write tools are required.

## Provenance

- Speakeasy MCP catalogue entry, `server/internal/mcpregistry/catalogue/entries/com.speakeasy/google-drive/versions/1.0.0.json` — observed 2026-12-17; remote URL, transport, title, hosted ownership, and search/read capability.
- `https://developers.google.com/workspace/guides/create-project` — observed 2026-12-17; Google Cloud project path.
- `https://developers.google.com/workspace/guides/enable-apis` — observed 2026-12-17; API Library path and enablement flow.
- `https://developers.google.com/workspace/guides/configure-oauth-consent` — observed 2026-12-17; Google Auth platform Branding, Audience, test-user, and Data Access paths.
- `https://developers.google.com/workspace/guides/create-credentials` — observed 2026-12-17; Web application client and authorized redirect URI steps.
- `https://developers.google.com/workspace/drive/api/guides/api-specific-auth` — observed 2026-12-17; Drive scope capabilities and sensitivity classification.
- `https://support.google.com/cloud/answer/15549945?hl=en` — observed 2026-12-17; Internal and External audience behavior, Testing limits, and authorization expiry.
- `https://support.google.com/cloud/answer/15549257?hl=en` — observed 2026-12-17; exact-match redirect URI requirements and propagation timing.
- `https://support.google.com/a/answer/7281227?hl=en` — observed 2026-12-17; Workspace API controls and **Manage App Access** path.
- `https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification` — observed 2026-12-17; restricted-scope verification and security assessment.
- `https://accounts.google.com/.well-known/openid-configuration` — observed 2026-12-17; Google authorization-server discovery.
- GRW-662 — observed 2026-12-17; sanitized ticket source establishing that the hosted endpoint is available only on Speakeasy's network and is distinct from the provider's own MCP server.
- PR #340 hosted-server validation — observed 2026-12-18; confirmed Google as issuer, `drive.readonly` for search/read, `drive.file` for create/copy, and `drive` for arbitrary update/share/trash operations.
- `doctrine/speakeasy-setup.md` — observed 2026-12-17; current catalogue and manual OAuth setup flow.
