---
research_version: 1
slug: speakeasy-google-slides
researched_at: 2026-12-17T23:17:46Z
---

# Speakeasy-hosted Google Slides — Research Dossier

## Evidence boundary and provenance

This guide covers the Speakeasy-hosted Google Slides server, not Google's provider-hosted server at `slidesmcp.googleapis.com`.

- **Catalogue entry:** `com.speakeasy/google-slides`, version `1.0.0`, inspected in the adjacent AICP catalogue source on 2026-12-17. It describes a Speakeasy-hosted server for reading and editing Google Slides and publishes one streamable HTTP remote, `https://catalog.speakeasy.com/slides/mcp`.
- **GRW-665:** requests a separate guide for this hosted server and identifies the Microsoft 365 hosted-server guide as the setup model. It establishes that the provider-hosted Google server remains separate.
- **Hosted implementation evidence (internal, sanitized):** inspected 2026-12-17. The hosted server forwards each person's Google bearer token to the Slides API, requires the organization's manually registered Internal Google OAuth client, uses issuer `https://accounts.google.com`, and requires exactly the two presentation scopes recorded below.
- **Google public documentation:** the Google Auth platform, OAuth client, Slides scopes, and API-enablement pages listed in Provenance were checked on 2026-12-17.
- **Inherited Speakeasy evidence:** dashboard labels and behavior come from `doctrine/speakeasy-setup.md`, checked against AICP source on 2026-12-12. OAuth-client behavior comes from `doctrine/ai-control-plane-oauth.md`, revision observed 2026-09-15.

## Server facts

- Product: Speakeasy-hosted Google Slides MCP server for reading and editing presentations.
- Catalogue name: `com.speakeasy/google-slides`.
- Remote URL: `https://catalog.speakeasy.com/slides/mcp`.
- Transport: `streamable-http`.
- The remote is a single shared endpoint and is installed **From the catalog** (`speakeasy_add_server: catalog`).
- Authentication: per-user Google OAuth 2.0 using the organization's manually registered **Internal** **Web application** client. Dynamic registration is not used.
- Issuer: `https://accounts.google.com`.
- The hosted server is stateless for Google authorization: it forwards each person's Google bearer token to the Google Slides API.
- Required Google API: Google Slides API only. Do not enable Google Drive API or Google Sheets API for this server.
- Exact full-tool scopes:
  - Read tools: `https://www.googleapis.com/auth/presentations.readonly`
  - Create and edit tools: `https://www.googleapis.com/auth/presentations`
- No Drive or Sheets scopes are used.
- No hosted-server-specific paid plan or licence gate is documented.

The catalogue hostname is network-internal. The OAuth probe on 2026-12-17 could not resolve the endpoint from the public research environment, so it could not observe the 401 challenge or protected-resource metadata. This does not indicate a broken endpoint. The sanitized hosted implementation evidence establishes manual registration and the issuer; the guide does not claim successful public probing.

## Credential flow

An administrator uses a Google Cloud project associated with the organization to enable the Google Slides API, configure an **Internal** app in Google Auth platform, and create a **Web application** OAuth client.

1. `enable-google-slides-apis` enables **Google Slides API** only.
2. `configure-oauth-consent` configures **Branding**, selects the **Internal** audience, and adds exactly the two presentation scopes. If an existing Google Auth application is not Internal, use another organization-associated project with an Internal audience, then restart at `enable-google-slides-apis` so the API and OAuth client use the same project.
3. `create-oauth-client` creates a **Web application**, registers `{{ gram.oauth.callback_url }}` under **Authorized redirect URIs**, and selects **Use this client for an AI-powered agent**.
4. `copy-oauth-credentials` stores the **Client ID** and one-time-visible **Client secret** in an approved secret store. If the dialog closes before the secret is copied, reopen **Google Auth platform** > **Clients**, select the client, click **Add Secret**, and copy the replacement secret.
5. Speakeasy uses `https://accounts.google.com`, manual registration, the client ID, client secret, and exact two-scope list. Each connecting person signs in with an account in the organization and needs access to the intended presentations.

## Speakeasy setup

Render only the catalogue path.

- In **MCP Gateway** > **MCP**, select **Add new**, choose **From the catalog**, search for `Google Slides`, open the entry, and select **Add**.
- The catalogue entry has exactly one endpoint, `https://catalog.speakeasy.com/slides/mcp`; do not offer an endpoint choice that is not in the entry.
- Choose **User identity** when identity is offered. Complete the normal catalogue flow and open the server's settings if identity setup is incomplete.
- In **Settings > Sign-in > Credentials**, retain an enabled matching Google credential or add one with **Each person's own account**, **New from scratch**, authorization server `https://accounts.google.com`, manual registration, the client ID, client secret, and the two presentation scopes.
- If the server remains disabled after credentials are configured, use **Settings > General > Availability**, choose **Enabled**, and save.
- Further reading: `https://developers.google.com/workspace/slides/api/guides/overview`.

## External setup anchors

### Enable the Google Slides API {#enable-google-slides-apis}

Enable **Google Slides API** only in the selected project.

### Configure the OAuth consent screen {#configure-oauth-consent}

Configure the **Internal** audience and the two documented Google Slides scopes. An existing non-Internal application requires another organization-associated project with an Internal audience.

### Create the OAuth client {#create-oauth-client}

Register a **Web application** and `{{ gram.oauth.callback_url }}`.

### Copy the OAuth credentials {#copy-oauth-credentials}

Store the client ID and one-time-visible client secret in an approved secret store. If it is missed, add and copy a replacement secret from the client details page.

## Speakeasy anchors

### Add the server in Speakeasy {#add-server-in-speakeasy}

Install `com.speakeasy/google-slides` from the catalogue.

### Connect your credentials {#connect-speakeasy-credentials}

Configure or recover per-user Google OAuth.

## Provenance

| Fact | Locator | Observed |
| --- | --- | --- |
| Catalogue name, description, endpoint, transport, version | Adjacent AICP catalogue entry `server/internal/mcpregistry/catalogue/entries/com.speakeasy/google-slides/versions/1.0.0.json` | 2026-12-17 |
| Separate hosted server and requested example | GRW-665 | 2026-12-17 |
| Token forwarding, Internal manual OAuth, issuer, API, and exact scopes | Internal hosted implementation evidence (sanitized summary; no private locator) | 2026-12-17 |
| Enable Google Workspace APIs | https://developers.google.com/workspace/guides/enable-apis | 2026-12-17 |
| Configure Google Auth platform | https://developers.google.com/workspace/guides/configure-oauth-consent | 2026-12-17 |
| OAuth Web application, redirect URI, and one-time client-secret visibility | https://developers.google.com/identity/protocols/oauth2/web-server | 2026-12-17 |
| Client-secret replacement with Add Secret | https://support.google.com/cloud/answer/15549257#client-secret-hashing | 2026-12-17 |
| Google issuer and OAuth endpoints | https://accounts.google.com/.well-known/openid-configuration | 2026-12-17 |
| Google Slides OAuth scope classifications | https://developers.google.com/workspace/slides/api/scopes | 2026-12-17 |
| Speakeasy catalogue and credential flow | `doctrine/speakeasy-setup.md` | 2026-12-17 |
| Speakeasy OAuth client capabilities | `doctrine/ai-control-plane-oauth.md` | 2026-12-17 |

## Research limitations and open questions

- The network-internal remote could not be probed from this environment, so its live protected-resource metadata remains unobserved publicly. The hosted implementation evidence resolves the issuer, registration method, API, token behavior, and scope contract.
- Public sources do not document a hosted-server-specific plan requirement.
