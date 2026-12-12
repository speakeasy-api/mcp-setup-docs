---
research_version: 1
slug: gmail
researched_at: 2026-12-09T02:51:17Z
---

# Gmail — Research Dossier

## Server facts

- Gmail operates a global remote MCP server at `https://gmailmcp.googleapis.com/mcp/v1`. The current reference also lists a `/mcp/v1self` endpoint, but `/mcp/v1` remains the documented general toolset endpoint used by this guide.
- Google describes the transport as HTTP. The endpoint is an HTTP MCP endpoint and its examples negotiate `application/json` and `text/event-stream`; represent it as `streamable-http` in Metadata.
- Authentication is OAuth 2.0 with a manually registered web-application client ID and client secret. Google and Google Cloud remote MCP servers do not support Dynamic Client Registration or OAuth Client ID Metadata Documents.
- The Gmail MCP setup page no longer requires the Google Workspace Developer Preview Program. Its current prerequisites are a Google Cloud project and an MCP host. The separate Developer Preview page still describes that program, but no longer supports a Gmail-specific enrollment requirement.
- Google offers a personal-mode quick setup and a multi-user or custom setup. This guide uses the multi-user or custom path because a Speakeasy server can be authorized by multiple users and needs the Speakeasy callback URI.
- Setup requires permission to enable services in the Google Cloud project. Google's Service Usage documentation identifies **Service Usage Admin** (`roles/serviceusage.serviceUsageAdmin`) as the role needed to enable APIs. A project creator already has the needed permissions.
- The project must have both **Gmail API** (`gmail.googleapis.com`) and **Gmail MCP API** (`gmailmcp.googleapis.com`) enabled.
- The OAuth consent configuration for this guide allows the four scopes in Google's current Gmail MCP setup page:
  - `https://www.googleapis.com/auth/gmail.readonly`
  - `https://www.googleapis.com/auth/gmail.compose`
  - `https://www.googleapis.com/auth/gmail.modify`
  - `https://www.googleapis.com/auth/gmail.settings.basic`, required only when calling `create_filter`
- A user-delegated OAuth client that calls the Gmail MCP server must have **Use this client for an AI-powered agent** selected. Google recommends creating a separate client when an existing client cannot be updated or also supports non-agent features.
- Google documents no paid plan requirement for the Gmail MCP server.

## Credential flow

An administrator enables the Gmail and Gmail MCP APIs, configures the project's Google Auth consent settings, and creates an OAuth client with **Application type** set to **Web application** and **Use this client for an AI-powered agent** selected. In that client, the administrator adds `{{ gram.oauth.callback_url }}` under **Authorized redirect URIs** by clicking **+ Add URI**. The resulting **Client ID** and **Client Secret** are pasted into the **Manual** client fields of the server's **Identity** section in Speakeasy.

Google's Gmail MCP page documents the same client-creation pattern for other MCP hosts, each with that host's callback URI. The Speakeasy callback template is therefore the per-client value used in the documented **Authorized redirect URIs** field. Google Cloud support says the full client secret is visible and downloadable only at creation; store it securely before closing the result.

## Console walkthrough

Start at the [Google Cloud console](https://console.cloud.google.com/) with the intended project selected. The API Library flow leads from selecting an API to its detail page and **Enable** action. Google's Gmail setup page also supplies direct API-enablement links.

### Enable the Gmail API {#enable-gmail-api}

- Open **APIs & Services** > **API Library** and confirm the intended project in the resource selector.
- Search **Search for APIs & Services** for `Gmail API`, select **Gmail API**, and click **Enable**.

### Enable the Gmail MCP API {#enable-gmail-mcp-api}

- Return to **APIs & Services** > **API Library**.
- Search for `Gmail MCP API`, select **Gmail MCP API**, and click **Enable**.

### Configure the OAuth consent screen {#configure-oauth-consent}

- Open **Google Auth Platform** > **Branding**. If **Google Auth Platform not configured yet** appears, click **Get Started**.
- Enter an app name and support email, choose **Internal** when available or **External** otherwise, enter a notification email, accept the Google API Services User Data Policy if appropriate, and create the configuration.
- For an **External** audience, add the people who will authorize the initial connections under **Audience** > **Test users**.
- Open **Data Access** > **Add or Remove Scopes**. Under **Manually add scopes**, add the four Gmail scopes listed above, then click **Add to Table**, **Update**, and **Save**.
- If Google Auth Platform is already configured, retain the organization's approved branding and audience, add test users when applicable, and add the required scopes under **Data Access**.

### Create the OAuth client {#create-oauth-client}

- Open **Google Auth Platform** > **Clients**, click **Create Client**, and select **Web application**.
- Enter an approved name, add `{{ gram.oauth.callback_url }}` under **Authorized redirect URIs**, and select **Use this client for an AI-powered agent**.
- Before clicking **Create**, prepare an approved secret manager. Google displays and permits downloading the full client secret only when it is created.
- Copy the **Client ID** and **Client Secret** for Speakeasy. If the secret is missed, Google Cloud support documents disabling and deleting the missed secret, then using **Add Secret** to create and immediately store a replacement.

## Speakeasy setup facts

- Add the server through **MCP Gateway** > **MCP** > **Add new** > **Hosted remotely** using `https://gmailmcp.googleapis.com/mcp/v1`, then verify connectivity and select **User Identity**.
- The protected-resource metadata names `https://accounts.google.com/` as the authorization server. Google's authorization-server metadata publishes authorization and token endpoints but no `registration_endpoint` or Client ID Metadata Document support, so use **Manual** registration.
- Paste the Google **Client ID** and **Client secret**. Under **Advanced > Scope**, enter the four consented scopes space-separated on one line.
- The protected-resource metadata currently advertises 21 Gmail scopes, including `https://mail.google.com/`. Leaving **Scope** blank would request more access than the client configured in this guide, so the guide must supply the explicit scope string.
- Save the identity settings, then enable the server under **Settings > Danger Zone > Server Availability**.

## Revalidation findings and limitations

- Revalidation changed the guide: removed the obsolete Developer Preview enrollment gate, added the two newly documented general Gmail scopes, and added the required AI-powered-agent client setting.
- The callback placeholder and Speakeasy flow were checked against the repository's current `doctrine/speakeasy-setup.md`; no product-flow wording change was needed beyond the updated scope string.
- The official console entry URL and current first-party documentation were checked without signing into an organization-specific Google Cloud project. Exact labels and transitions come from Google's current setup and service-usage pages rather than an authenticated console walkthrough.
- The Google Workspace Developer Preview page was checked to resolve the old requirement. It remains a live general program page, but the current Gmail MCP setup page no longer ties Gmail MCP access to it.
- No paid-plan requirement was found in the checked first-party Gmail MCP documentation.

## Source inventory

- Google for Developers (`developers.google.com`): Gmail MCP setup, Gmail MCP reference, and the Workspace Developer Preview Program.
- Google Cloud Documentation (`docs.cloud.google.com`): Google MCP authentication and Service Usage administration.
- Google Cloud Platform Console Help (`support.google.com/cloud`): OAuth client administration and one-time client-secret visibility.
- Google Cloud console (`console.cloud.google.com`): official console entry URL.
- Provider metadata: Gmail protected-resource metadata and Google authorization-server metadata.
- Speakeasy doctrine: current repository instructions for the add-server and manual OAuth flow.

### Sources

- `https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server` — observed 2026-12-09T02:51:17Z; page last updated 2026-12-01 UTC. Backs prerequisites, setup modes, both required services, consent navigation, four scopes, AI-powered-agent setting, web client creation, endpoint, and OAuth flow.
- `https://developers.google.com/workspace/gmail/api/reference/mcp` — observed 2026-12-09T02:51:17Z; page last updated 2026-11-26 UTC. Backs the `/mcp/v1` and `/mcp/v1self` Gmail MCP endpoints.
- `https://developers.google.com/workspace/preview` — observed 2026-12-09T02:51:17Z; page last updated 2026-12-07 UTC. Checked to resolve the former preview requirement; it describes the general program but does not establish a current Gmail MCP enrollment gate.
- `https://docs.cloud.google.com/mcp/authenticate-mcp` — observed 2026-12-09T02:51:17Z; page last updated 2026-12-03 UTC. Backs manual OAuth clients and the lack of Dynamic Client Registration and OAuth Client ID Metadata Documents.
- `https://docs.cloud.google.com/service-usage/docs/enable-disable` — observed 2026-12-09T02:51:17Z; page last updated 2026-12-03 UTC. Backs **Service Usage Admin**, project selection, **APIs & Services** > **API Library**, API search, and **Enable**.
- `https://support.google.com/cloud/answer/15549257?hl=en` — observed 2026-12-09T02:51:17Z. Backs **Google Auth Platform** > **Clients**, **Create Client**, **Use this client for an AI-powered agent**, one-time full-secret visibility, and secret rotation controls.
- `https://console.cloud.google.com/` — observed 2026-12-09T02:51:17Z. Official Google Cloud console entry URL.
- `doctrine/speakeasy-setup.md` at repository snapshot `b605f1a7e265` — observed 2026-12-09T02:51:17Z. Backs the Speakeasy add-server, Identity, **Manual**, **Advanced > Scope**, and **Server Availability** flow.
- `https://gmailmcp.googleapis.com/.well-known/oauth-protected-resource/mcp/v1` — observed 2026-12-09T02:51:17Z. Backs the resource URL, Google issuer, and 21 advertised scopes.
- `https://accounts.google.com/.well-known/oauth-authorization-server` — observed 2026-12-09T02:51:17Z. Backs the authorization and token endpoints and the absence of a registration endpoint.
- Operator note: Speakeasy MCP Catalog query `gmail` returned `overridden-custom-remote`; observed 2026-08-20T19:49:41Z. This prior observation continues to back `speakeasy_add_server: custom-remote`; it was not rechecked during this docs-only revalidation.
