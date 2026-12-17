---
research_version: 1
slug: pagerduty
researched_at: "2026-12-17T01:52:15Z"
---

# PagerDuty — Research Dossier

## Source ruling

PagerDuty's **PagerDuty MCP Server** page is the primary source for the hosted
server, regional endpoints, account-based authorization, and the manual OAuth
fallback. **MCP CIMD Clients** is authoritative for which clients PagerDuty
permits to use CIMD. **Register an App** and **OAuth Functionality** provide the
provider-console path, required role, OAuth choices, redirect URL, and
credentials. Live endpoint metadata supplies OAuth discovery facts.

## Server facts

- **Remote URL:** `https://mcp.pagerduty.com/mcp`. This is PagerDuty's default
  US-region endpoint and the only endpoint in the `com.pagerduty/mcp` catalogue
  entry. PagerDuty also documents `https://mcp.eu.pagerduty.com/mcp` for EU
  accounts, but the fixed catalogue entry does not offer it; this guide must not
  ask catalogue users to choose it.
- **Transport:** Streamable HTTP. PagerDuty requires an HTTP-based remote MCP
  client, and the fixed catalogue entry declares streamable HTTP.
- **Capabilities:** tools can list and triage incidents; inspect on-call
  coverage, services, teams, escalation policies, and change events; and take
  actions such as acknowledging or resolving incidents and adding notes. The
  server filters tools according to the account's plan, enabled capabilities,
  and the authorizing user's PagerDuty permissions.
- **Authentication Option:** per-user OAuth authorization code with PKCE
  `S256`, using a manually registered confidential client. Each person signs in
  to PagerDuty and acts with their existing permissions.
- **CIMD limitation:** the endpoint advertises Client ID Metadata Documents,
  but PagerDuty allows CIMD only for its documented supported clients. The
  published list is ChatGPT, Claude, Claude Code, Visual Studio Code, Codex, and
  GitHub Copilot CLI. Speakeasy is not listed. PagerDuty says other clients
  must use a Client ID and Client Secret. Dynamic Client Registration is not
  supported.
- **Account and role requirements:** every authorizing person needs a valid
  PagerDuty account and the permissions needed for the tools they will use. A
  Manager, Global Admin, or Account Owner must register the app; PagerDuty says
  App Registration is available only to those base roles.
- **OAuth access:** use **Classic User OAuth** with `write` access so the
  unfiltered catalogue endpoint can expose both read and write operations.
  PagerDuty defines `write` as read/write access to resources available to the
  authorizing user. The app's access remains the intersection of this setting
  and that user's permissions.
- **Speakeasy MCP Catalog:** the existing entry is `com.pagerduty/mcp`, titled
  **PagerDuty**, with fixed endpoint `https://mcp.pagerduty.com/mcp` and no
  explicit authentication field. Per the ticket, catalogue installation is
  required.

## Credential flow

1. A PagerDuty Manager, Global Admin, or Account Owner opens **Integrations >
   Developer Tools > App Registration**, creates an app from **My Apps**, and
   opens its configuration.
2. Under **Functionality**, the administrator selects **Add** on the **OAuth**
   card, chooses **Classic User OAuth**, grants `write` access, and registers
   `{{ gram.oauth.callback_url }}` as the redirect URL.
3. Saving OAuth functionality presents the Client ID and Client Secret. The
   administrator stores both securely; PagerDuty says to treat the secret like
   a password.
4. An unauthenticated initialize request to the remote returns `401` with a
   `resource_metadata` challenge naming
   `https://mcp.pagerduty.com/.well-known/oauth-protected-resource/mcp`.
5. Protected-resource metadata names
   `https://app.pagerduty.com/global/oauth/anonymous` as the Authorization
   Server. Its metadata publishes the authorization and token endpoints,
   advertises CIMD, does not publish a registration endpoint, and supports PKCE
   `S256`, authorization-code, and refresh-token grants.
6. In Speakeasy, the administrator configures the discovered PagerDuty issuer
   with manual Client ID and Client Secret credentials and scope `write`.
7. At first use, each person signs in to PagerDuty or their organization's SSO
   and approves access. PagerDuty returns that person to the client.

## Console walkthrough

### Register the PagerDuty app {#register-pagerduty-app}

- Sign in to the PagerDuty customer account.
- Select **Integrations**, then **Developer Tools**, then **App Registration**
  to open **My Apps**.
- Select **New App**, enter a name and brief description, and complete the
  **New App** wizard. Open the resulting app from **My Apps**.
- Screenshot note: show **My Apps** with **New App** and the new app entry;
  redact organization-specific information.

### Configure OAuth {#configure-oauth}

- In the app's **Functionality** section, select **Add** on the **OAuth** card.
- On **Configure OAuth 2.0**, choose **Classic User OAuth** and `write` access.
- Add `{{ gram.oauth.callback_url }}` as the redirect URL.
- Select **Save**.
- Screenshot note: show **Configure OAuth 2.0** with **Classic User OAuth**,
  write access, and the redirect URL; redact organization-specific details.

### Copy the client credentials {#copy-client-credentials}

- Copy the **Client ID** and **Client Secret** to a password manager. PagerDuty
  directs operators to save both and treat the secret like a password.
- Screenshot note: show the credentials window with both values fully redacted.

## Speakeasy setup

- Remote URL: `https://mcp.pagerduty.com/mcp` (shared public US endpoint, not
  tenanted)
- `speakeasy_add_server`: `catalog`
- Catalogue entry: `com.pagerduty/mcp`, title **PagerDuty**
- Authentication Option: OAuth with manual registration (`pagerduty-oauth`)
- Identity mode: **User identity** / **Each person's own account**
- Issuer: `https://app.pagerduty.com/global/oauth/anonymous`
- Registration method: manual; CIMD is advertised but PagerDuty does not list
  Speakeasy as a permitted CIMD client, and DCR is absent
- Client fields: **Client ID** and required **Client Secret** from
  `external.md#copy-client-credentials`
- Scope override: `write`
- Redirect URI: `{{ gram.oauth.callback_url }}`, registered in
  `external.md#configure-oauth`
- Probe outcome: `401` with a `resource_metadata` challenge; PRM and issuer
  discovery succeeded
- Availability: if the server remains disabled after credential setup, open
  **Settings > General > Availability**, choose **Enabled**, select **Save**,
  then **Continue** if prompted
- Further reading:
  `https://docs.pagerduty.com/ai-automation/advance/pagerduty-mcp-server`

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use the catalogue path in `doctrine/speakeasy-setup.md`: open **MCP**, select
**Add new**, choose **From the catalog**, find **PagerDuty**, add it with **User
identity**, and follow the displayed completion outcome. Because PagerDuty
cannot dynamically register Speakeasy, the server can remain disabled until
manual credentials are configured; use **Finish setup** when offered.

### Connect your credentials {#connect-speakeasy-credentials}

Open **Settings > Sign-in > Credentials** and look for a PagerDuty credential
that uses **Manual** registration and whose Client ID matches the PagerDuty app
registered in External setup. Keep that credential when enabled, or select
**Turn on** when disabled. Turn off a PagerDuty credential that uses automatic
CIMD registration or a different Client ID; PagerDuty does not permit Speakeasy
to use CIMD. If no matching manual credential is enabled, select **Add
credential** and configure **Each person's own account** against
`https://app.pagerduty.com/global/oauth/anonymous` with **New from scratch**,
**Manual** client type, the matching **Client ID**, required **Client Secret
(optional)**, and `write` under **Scopes**. Confirm the displayed **Redirect
URI** matches the value registered with PagerDuty, then add the credential. If
the server remains disabled after setup, enable it under **Settings > General >
Availability**. Each person signs in to PagerDuty when first prompted.

## Research limitations and open questions

- The OAuth registration was not exercised end to end because that would
  require an authorized PagerDuty account and would create credentials. Public
  documentation and live discovery agree on manual confidential OAuth, issuer,
  endpoints, PKCE, and the required credential fields.
- PagerDuty documents an EU endpoint, but the assigned catalogue entry contains
  only the US endpoint. This guide intentionally follows the catalogue and does
  not offer the EU endpoint.

## Sources

- [PagerDuty MCP Server](https://docs.pagerduty.com/ai-automation/advance/pagerduty-mcp-server)
  — observed `2026-12-17`; server capabilities, requirements, regional
  endpoints, authentication, manual OAuth fallback, scopes, and sign-in flow.
- [MCP CIMD Clients](https://docs.pagerduty.com/ai-automation/advance/pagerduty-mcp-server/cimd-clients)
  — observed `2026-12-17`; CIMD client allowlist, required admin installation,
  and the manual OAuth requirement for other clients.
- [Register an App](https://docs.pagerduty.com/developer/register-an-app) —
  observed `2026-12-17`; role requirement, console path, app creation, and
  adding OAuth functionality.
- [OAuth Functionality](https://docs.pagerduty.com/developer/oauth-functionality)
  — observed `2026-12-17`; Classic User OAuth access, confidential clients,
  PKCE, redirect URLs, Client ID, and Client Secret.
- `https://mcp.pagerduty.com/mcp` — observed `2026-12-17`; `401` response and
  RFC 9728 resource metadata challenge.
- `https://mcp.pagerduty.com/.well-known/oauth-protected-resource/mcp` —
  observed `2026-12-17`; resource identifier, Authorization Server, scopes,
  and bearer-token method.
- `https://app.pagerduty.com/.well-known/oauth-authorization-server/global/oauth/anonymous`
  — observed `2026-12-17`; issuer, OAuth endpoints, CIMD, grants, client
  authentication methods, and PKCE method; no DCR endpoint.
- `doctrine/speakeasy-setup.md` — observed `2026-12-17`; canonical
  Speakeasy-side setup flow, labels, and fixed anchors.

## Provenance

The public documentation inventory included PagerDuty's MCP server overview,
its linked CIMD client page, app registration guide, OAuth functionality guide,
and live OAuth metadata. The retired local-server repository and client-specific
configuration examples were not used because the catalogue installs the hosted
server directly and this guide covers only first connection.
