---
research_version: 1
slug: speakeasy-google-docs
researched_at: 2026-12-18T06:30:17Z
---

# Google Docs via Speakeasy — Research Dossier

## Server facts

- **Product:** Speakeasy-hosted Google Docs MCP server for reading and editing documents. It is distinct from Google's Workspace MCP server documented by `guides/google-docs`.
- **Catalogue identity:** `com.speakeasy/google-docs`, title **Google Docs**. The entry is published.
- **Remote:** `https://catalog.speakeasy.com/docs/mcp`, `streamable-http`, one shared endpoint (`tenanted: false`).
- **Catalog path:** the published entry and fixed endpoint select `speakeasy_add_server: catalog`. The alias `com.speakeasy/google-docs` resolves this guide without attaching the existing Google-hosted guide to the entry.
- **Authentication:** delegated Google OAuth with a manually registered **Web application** client. Each person signs in with their own Google account, and Google limits access to documents that account can use.
- **Authorization server:** `https://accounts.google.com`. Google's OpenID configuration publishes the browser authorization and token endpoints. Google does not publish DCR or CIMD for this flow, so the client registration is manual.
- **Scope:** `https://www.googleapis.com/auth/documents`. Google documents this as the scope to see, edit, create, and delete all Google Docs documents. The hosted server's catalogue description promises both read and edit access, so a read-only scope is insufficient.
- **API prerequisite:** enable **Google Docs API** (`docs.googleapis.com`) in the Google Cloud project that owns the OAuth client.
- **Probe outcome:** `mise run probe-mcp-oauth -- https://catalog.speakeasy.com/docs/mcp` could not reach the private `catalog.speakeasy.com` host from the public research environment. No public endpoint result was treated as evidence that the server is unavailable.

## Credential flow

An administrator uses a Google Cloud project to enable the Google Docs API, configure Google Auth platform, and create an OAuth client. The administrator needs permission to enable services and create OAuth credentials. Each connecting person needs a Google account with access to the intended documents.

Create a **Web application** OAuth client and register `{{ gram.oauth.callback_url }}` under **Authorized redirect URIs**. Select **Use this client for an AI-powered agent** when Google offers it. The resulting values are:

| Value | Google origin |
| --- | --- |
| Client ID | **OAuth 2.0 client created** in {#copy-oauth-credentials} |
| Client secret | **Client secrets** in {#copy-oauth-credentials}; copy it when shown |

For an **External** audience in **Testing**, add every connecting account under **Test users**. Google documents a 100-user limit for testing projects and seven-day authorizations for non-basic scopes. **Internal** is available only to projects associated with a Google Cloud organization and limits authorization to that organization.

## Console walkthrough

Sign in to [Google Cloud console](https://console.cloud.google.com). Use the project selector in the toolbar to select the project that will own the integration, or select **New Project**, enter the organization-approved values, and select **Create**.

### Enable the Google Docs API {#enable-google-docs-api}

Open **APIs & Services** > **Library**, search for **Google Docs API**, open it, and select **Enable**. If the page shows **Manage**, the API is already enabled.

### Configure the OAuth consent screen {#configure-oauth-consent}

1. Open **Google Auth platform** > **Branding**.
2. If **Google Auth platform not configured yet** appears, select **Get Started**.
3. Under **App Information**, enter a recognizable **App name**, such as `Google Docs via Speakeasy`.
4. In **User support email**, select a monitored address approved by the application or security owner.
5. Select **Next**.
6. Under **Audience**, select **Internal** when every connecting person belongs to the project's Google Workspace organization. Otherwise, select **External**.
7. Select **Next**.
8. Under **Contact Information**, enter a monitored **Email address**.
9. Select **Next**.
10. Under **Finish**, review the Google API Services User Data Policy with the application or security owner.
11. If approved, select **I agree to the Google API Services: User Data Policy**.
12. Select **Continue**, then select **Create**.
13. Open **Data Access**, then select **Add or Remove Scopes**.
14. Under **Manually add scopes**, enter `https://www.googleapis.com/auth/documents`.
15. Select **Add to Table**, select **Update**, then select **Save**.
16. For an **External** audience in **Testing**, open **Audience**.
17. Under **Test users**, select **Add users**, enter every connecting person's Google Account email address, then select **Save**.

If Google Auth platform was already configured, open **Audience** and confirm that it includes every person who needs to connect. Retain the organization's approved **Branding** and **Audience** settings and add only the required scope and test users. If the existing audience excludes a connecting person, select a suitable project and enable the Google Docs API there before continuing.

### Create the OAuth client {#create-oauth-client}

1. Open **Google Auth platform** > **Clients**.
2. Select **Create client**.
3. In **Application type**, select **Web application**.
4. In **Name**, enter a recognizable name, such as `Speakeasy AI Control Plane`.
5. Under **Authorized redirect URIs**, select **+ Add URI**.
6. In **URIs**, enter `{{ gram.oauth.callback_url }}`.
7. Select **Use this client for an AI-powered agent** when that option appears.
8. Prepare an approved secret store before selecting **Create** because the next dialog displays the client secret.
9. Select **Create**.

### Copy the OAuth credentials {#copy-oauth-credentials}

1. In **OAuth 2.0 client created**, copy the **Client ID** to the approved secret store.
2. Under **Client secrets**, copy the **Client secret** to the same store.

If the dialog closes before the secret is copied, return to **Google Auth platform** > **Clients**, select the OAuth client, and select **Add Secret** under **Client secrets**. Copy the new secret when it appears. Google allows at most two secrets; disable and delete an unused secret first when two already exist.

## Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**, then select **Add new** to open **Add MCP server**. Choose **From the catalog**. On **MCP Catalog**, search for **Google Docs**, open the published `com.speakeasy/google-docs` entry, and select **Add**. Under **Identity**, select **User identity** when the choice appears. Select **Add to Project** when shown. If the button says **Continue**, select it, then select **Skip** on **Guardrails**. When **Setup** opens, continue with the credential flow below. If the server is added but disabled, select **Finish setup** to open **Settings > Sign-in** and configure the credential. If **Added to your project** appears instead, select **View server**.

### Connect your credentials {#connect-speakeasy-credentials}

If setup opens during installation, use it. Otherwise, open **Settings > Sign-in > Credentials**. Keep an enabled credential that matches this server and `https://accounts.google.com`, or select **Turn on** if the matching credential is disabled. Only when no matching credential exists, select **Add credential**, choose **Each person's own account**, keep **New from scratch**, and confirm the **Authorization Server** is `https://accounts.google.com`. If **Client type** appears, select **Manual**. Enter the client ID and required client secret from {#copy-oauth-credentials}. Under **Scopes**, enter `https://www.googleapis.com/auth/documents`, then select **Add credential**.

If the server remains disabled after credential setup, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted. The first time each person uses the server, Google prompts them to authorize the application with their own account.

## Research limitations

- The hosted endpoint is intentionally reachable only on Speakeasy's network, so its live protected-resource metadata and tool list could not be observed from this environment.
- No public README for Speakeasy's hosted implementation was available. The server capability boundary comes from the published catalogue description; Google OAuth behavior, console labels, and scope semantics come from Google's documentation.
- The exact installation outcome after **Add to Project** depends on whether the dashboard completes identity setup inline or opens **Setup**. The guide uses the canonical recovery path in **Settings > Sign-in > Credentials**.

## Operator decisions

None.

## Provenance

Source inventory: the Speakeasy catalogue entry and endpoint, Google Auth platform documentation, Google Docs scope documentation, Google OAuth web-server documentation, Google OpenID discovery, and the canonical Speakeasy setup doctrine. No provider documentation describes Speakeasy's hosted implementation.

- [Speakeasy Google Docs catalogue entry](https://github.com/speakeasy-api/aicp/tree/main/server/internal/mcpregistry/catalogue/entries/com.speakeasy/google-docs), observed 2026-12-18: catalogue name, title, description, publication state, remote URL, and transport.
- `https://catalog.speakeasy.com/docs/mcp`, probed 2026-12-18: private-network reachability limitation; no public failure was used as a server-health finding.
- [Configure the OAuth consent screen and choose scopes](https://developers.google.com/workspace/guides/configure-oauth-consent), observed 2026-12-18: Google Auth platform flow, audience choices, test users, and scope configuration.
- [Choose Google Docs API scopes](https://developers.google.com/workspace/docs/api/auth), observed 2026-12-18: `documents` scope semantics.
- [Using OAuth 2.0 for Web Server Applications](https://developers.google.com/identity/protocols/oauth2/web-server), observed 2026-12-18: web application client type, redirect URI, client credentials, and per-user authorization.
- [Manage OAuth Clients](https://support.google.com/cloud/answer/15549257), observed 2026-12-18: one-time secret display, **Add Secret** recovery path, and the two-secret limit.
- [Google OpenID configuration](https://accounts.google.com/.well-known/openid-configuration), observed 2026-12-18: issuer and authorization/token endpoints.
- `doctrine/speakeasy-setup.md`, revision in this checkout observed 2026-12-18: catalog installation and credential recovery labels.
- `doctrine/ai-control-plane-oauth.md`, revision in this checkout observed 2026-12-18: manual OAuth client support and callback behavior.
