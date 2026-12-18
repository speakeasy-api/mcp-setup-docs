---
research_version: 1
slug: speakeasy-gmail
researched_at: 2026-12-18T00:00:00Z
---

# Speakeasy-hosted Gmail — Research Dossier

## Evidence boundary and provenance

GRW-663 fixes the published catalogue identity, description, and remote for this guide. The catalogue entry is also present in the adjacent AICP checkout at `server/internal/mcpregistry/catalogue/entries/com.speakeasy/google-gmail/versions/1.0.0.json`, inspected 2026-12-18. This is a different server from Google's Gmail MCP server documented by `guides/gmail`.

Public Google documentation establishes the provider-side OAuth client workflow, Gmail API scopes, Google Workspace app-access policy, and Google authorization endpoints. The existing live Speakeasy guide for this server establishes the deployed callback, five-scope Google client configuration, blank Control Plane scope override, and Workspace policy step. Maintainer validation in mcp-setup-docs#346 confirms that overriding the server with only `gmail.readonly` and `gmail.compose` lets people sign in and list tools but causes insufficient-scope errors for labeling messages and creating filters.

The hosted server implementation is not publicly available. A probe of `https://catalog.speakeasy.com/gmail/mcp` on 2026-12-18 could not resolve the public host, so it did not establish the protected-resource metadata, advertised scopes, CIMD support, DCR support, or runtime behavior. Per GRW-663, that DNS failure is not treated as an endpoint failure.

## Server facts

- **Catalogue identity:** `com.speakeasy/google-gmail`.
- **Title:** Gmail.
- **Description:** `Speakeasy-hosted MCP server for searching, reading, and drafting Gmail messages.`
- **Remote:** `https://catalog.speakeasy.com/gmail/mcp`, using streamable HTTP. It is one shared, non-tenanted endpoint.
- **Install path:** Speakeasy MCP Catalog only. The guide must not offer Google's separate `https://gmailmcp.googleapis.com/mcp/v1` endpoint or a Custom remote path.
- **Authentication model:** per-user Google OAuth with a manually registered web client is the setup path requested for the hosted example. Google documents that web OAuth clients use an authorized redirect URI and offers the **Use this client for an AI-powered agent** setting. The hosted endpoint's OAuth discovery could not be observed, so server-advertised scope and registration metadata remain unverified.
- **Working Google client scopes:** the live guide configures `gmail.readonly`, `gmail.modify`, `gmail.compose`, `gmail.send`, and `gmail.settings.basic` in Google Auth Platform. The Control Plane **Scope** field stays empty so the server can request the scopes each tool needs. Maintainer validation in mcp-setup-docs#346 confirms that overriding the request with only `gmail.readonly` and `gmail.compose` breaks labeling and filter tools with insufficient-scope errors.

## Credential flow

An administrator enables the Gmail API, configures Google Auth Platform with the five working scopes, and creates a **Web application** OAuth client. The client registers `{{ gram.oauth.callback_url }}` under **Authorized redirect URIs** and has **Use this client for an AI-powered agent** selected. The default callback is `https://ai.speakeasy.com/mcp/remote_login_callback`; organizations serving MCP servers from a custom domain register the callback shown in Speakeasy's Authorization Server sheet instead. The administrator saves the client ID and client secret. If Gmail is restricted for third-party apps, a Google Workspace security owner marks the client trusted for the connecting users. The administrator then configures a per-user credential for the catalog-installed server and leaves its **Scope** field empty. Each person signs in with their own Google account when first prompted.

Google's OAuth authorization-server metadata, observed 2026-12-18, documents issuer `https://accounts.google.com`, authorization endpoint `https://accounts.google.com/o/oauth2/v2/auth`, and token endpoint `https://oauth2.googleapis.com/token`. It does not advertise Dynamic Client Registration or OAuth Client ID Metadata Document support. Manual registration is therefore the documented path.

## Console walkthrough

Start at the [Google Cloud console](https://console.cloud.google.com/) with the intended project selected. Google documents the Gmail API and the Google Auth Platform pages used below.

### Enable the Gmail API {#enable-gmail-api}

- Open **APIs & Services** > **API Library** and confirm the intended project in the resource selector.
- In **Search for APIs & Services**, enter `Gmail API`, select **Gmail API**, then click **Enable**.
- This hosted guide does not instruct readers to enable **Gmail MCP API**; that API belongs to Google's distinct MCP server path and the hosted implementation has not been shown to require it.

### Configure the OAuth consent screen {#configure-oauth-consent}

Google's current Gmail MCP configuration page and Google Auth Platform flow establish these labels and order, observed 2026-12-18:

- Open **Google Auth Platform** > **Branding**. If **Google Auth Platform not configured yet** appears, click **Get Started**.
- Under **App Information**, enter an organization-approved **App name**, such as `Speakeasy-hosted Gmail`, choose a **User support email**, and click **Next**.
- Under **Audience**, choose **Internal** or **External**, then click **Next**.
- Under **Contact Information**, enter the notification **Email address**, then click **Next**.
- Under **Finish**, review the Google API Services User Data Policy. If accepted, select **I agree to the Google API Services: User Data Policy**, click **Continue**, then click **Create**.
- For an external app in testing, open **Audience**, click **Add users** under **Test users**, enter the first connecting people's email addresses, and click **Save**.
- Open **Data Access**, click **Add or Remove Scopes**, and add the five working scopes through **Manually add scopes**, **Add to Table**, **Update**, and **Save**:
  - `https://www.googleapis.com/auth/gmail.readonly`
  - `https://www.googleapis.com/auth/gmail.modify`
  - `https://www.googleapis.com/auth/gmail.compose`
  - `https://www.googleapis.com/auth/gmail.send`
  - `https://www.googleapis.com/auth/gmail.settings.basic`
- Google classifies the Gmail read and modify scopes as restricted. Production use by external users can require Google's verification and restricted-scope assessment processes. Internal apps remain limited to the Google Workspace organization.

### Create the OAuth client {#create-oauth-client}

Google's current client flow establishes these labels and behaviors, observed 2026-12-18:

- Open **Google Auth Platform** > **Clients**, click **Create Client**, and select **Web application**.
- Enter an organization-approved **Name**, such as `Speakeasy-hosted Gmail`. Under **Authorized redirect URIs**, click **+ Add URI** and add `{{ gram.oauth.callback_url }}`. The default Speakeasy callback is `https://ai.speakeasy.com/mcp/remote_login_callback`; for a custom domain, use the callback shown in Speakeasy's Authorization Server sheet.
- Select **Use this client for an AI-powered agent**.
- Create the client and save its client ID and client secret. Google's support documentation says the full secret is shown or downloadable only when it is created.
- If the full secret was not saved, reopen **Google Auth Platform** > **Clients**, select the client, disable and delete the missed secret under **Client secrets**, then click **Add Secret** and immediately save the replacement.

### Permit the app under Workspace policy {#permit-workspace-app}

- Skip this step only after the Workspace security owner confirms that Gmail is not **Restricted** for third-party apps.
- In the Google Admin console, open **Security** > **Access and data control** > **API controls** > **Manage App Access**.
- Under **Configured apps**, click **Configure new app**, search for the OAuth client ID, and select the matching app.
- Choose the organizational units containing the connecting users, set **Access to Google data** to **Trusted**, and click **Finish**.

## Speakeasy setup facts

The canonical dashboard flow comes from `doctrine/speakeasy-setup.md`, observed 2026-12-18.

### Add the server in Speakeasy {#add-server-in-speakeasy}

- Use `speakeasy_add_server: catalog`.
- Under **MCP Gateway**, open **MCP**, click **Add new**, choose **From the catalog**, search for `Gmail`, and identify the entry by the fixed Speakeasy-hosted description.
- The entry has exactly one endpoint: `https://catalog.speakeasy.com/gmail/mcp`. If endpoint selection appears, include that endpoint; do not offer alternatives.
- Select **User identity** for per-user OAuth.
- Select **Add to Project**; if the UI instead continues through **Guardrails**, skip adding a guardrail. Continue through the canonical **Setup**, **Finish setup**, or **View server** outcome shown by the dashboard.

### Connect your credentials {#connect-speakeasy-credentials}

- For recovery or manual credential setup, use **Settings > Sign-in > Credentials**, **Each person's own account**, **Add credential**, and **New from scratch** with Google's issuer and manual registration. Enter the client ID and client secret, confirm the callback URI, and leave **Scope** empty so the server requests the scopes each tool needs.
- If setup completes, enable the server under **Settings > General > Availability**. Each person completes Google's browser sign-in when first prompted.

## Open questions and limitations

1. **Endpoint OAuth metadata:** Public DNS resolution failed during the 2026-12-18 probe. The endpoint's PRM, issuer linkage, CIMD support, DCR support, and exact advertised scopes could not be established. DNS failure is recorded as an evidence limitation, not as endpoint failure.
2. **Hosted tools and validation:** No public source established a safe deterministic test call. The guide therefore stops at browser sign-in and connection status and does not invent a tool test.
3. **Catalogue post-add screen:** The catalogue record fixes the endpoint but not the exact post-add UI state. The guide follows the canonical catalogue flow and uses the canonical recovery path if automatic setup does not open.

## Source inventory

All public sources were fetched successfully on 2026-12-18 unless noted.

- GRW-663 — fixed catalogue identity, endpoint, transport, description, catalog install path, and direction not to treat public DNS failure as endpoint failure.
- `../aicp/server/internal/mcpregistry/catalogue/entries/com.speakeasy/google-gmail/versions/1.0.0.json` — published catalogue record, inspected 2026-12-18.
- [Live Speakeasy-hosted Gmail guide](https://www.speakeasy.com/docs/ai-control-plane/guides/speakeasy-gmail) — deployed five-scope client configuration, default and custom-domain callback instructions, blank Control Plane scope behavior, and Workspace app-access step.
- mcp-setup-docs#346 maintainer validation — reduced two-scope overrides reproduce insufficient-scope errors for labeling messages and creating filters.
- [Configure the Gmail MCP server](https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server) — current Google Auth Platform and AI-agent OAuth-client workflow; used only for provider-side OAuth setup, not as evidence about the distinct hosted endpoint.
- [Control which apps access Google Workspace data](https://support.google.com/a/answer/7281227) — Workspace API controls and trusted-app policy.
- [Choose Gmail API scopes](https://developers.google.com/workspace/gmail/api/auth/scopes) — definitions and sensitivity classifications for `gmail.readonly` and `gmail.compose`.
- [Configure OAuth clients for AI agents](https://support.google.com/cloud/answer/15549257?hl=en) — AI-agent client setting and client-secret handling.
- [Google OAuth authorization-server metadata](https://accounts.google.com/.well-known/openid-configuration) — issuer and OAuth endpoints.
- [Gmail API overview](https://developers.google.com/workspace/gmail/api/reference/rest) — Gmail API identity and provider reference.
- `doctrine/speakeasy-setup.md` — canonical catalog and credential UI labels, observed 2026-12-18.
- `doctrine/ai-control-plane-oauth.md` — Control Plane OAuth capabilities, observed 2026-12-18.
