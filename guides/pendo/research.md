# Pendo MCP server research dossier

## Scope and audience

This guide covers Pendo's remotely hosted MCP server for a Pendo subscription in one of the five regions Pendo documents. It is for an IT administrator who can enable the server and choose the matching regional endpoint, followed by users who authorize access with their own Pendo accounts. It does not cover service-account authentication, Claude managed authorization, or client-specific setup outside the Speakeasy AI Control Plane.

## Server and availability facts

- Pendo hosts the MCP server remotely. It provides Pendo analytics, metadata, guides, surveys, ideas, Orchestrate, Command Center, and other product data to MCP clients. [Pendo overview][overview]
- A subscription admin must enable MCP at **Settings > Subscription settings > AI access**. **Pendo MCP server (read-only tools)** allows query and retrieval. **Pendo MCP server (write tools)** is separate and optional. [Pendo connection guide][connect]
- MCP enablement applies to the whole subscription. When read-only tools are enabled, any user in the subscription, including a read-only user, can connect; every tool still runs with that user's Pendo role and permissions. Leaving write tools off prevents all users from using write tools through MCP. [Pendo overview][overview]
- Pendo documents OAuth with Streamable HTTP or SSE. This guide uses the documented Streamable HTTP endpoints. Users must already belong to the Pendo subscription and authenticate with Pendo credentials. [Pendo connection guide][connect]
- Pendo data is regionally isolated. The endpoint must use the same hostname as the Pendo login URL. A separate MCP connection is required for each subscription region. [Pendo connection guide][connect]

## Regional endpoints {#choose-pendo-region}

| Region | Login host | MCP endpoint | OAuth issuer |
| --- | --- | --- | --- |
| US | `app.pendo.io` | `https://app.pendo.io/mcp/v0/shttp` | `https://app.pendo.io` |
| US1 | `us1.app.pendo.io` | `https://us1.app.pendo.io/mcp/v0/shttp` | `https://us1.app.pendo.io` |
| EU | `app.eu.pendo.io` | `https://app.eu.pendo.io/mcp/v0/shttp` | `https://app.eu.pendo.io` |
| Japan | `app.jpn.pendo.io` | `https://app.jpn.pendo.io/mcp/v0/shttp` | `https://app.jpn.pendo.io` |
| Australia | `app.au.pendo.io` | `https://app.au.pendo.io/mcp/v0/shttp` | `https://app.au.pendo.io` |

Pendo publishes all five endpoints in its connection guide. On 2026-12-18, unauthenticated `initialize` requests to every endpoint returned HTTP 401 with an OAuth protected-resource metadata challenge. Each protected-resource document named the same regional host as its authorization server. Authorization-server metadata on every host advertised PKCE S256, CIMD (`client_id_metadata_document_supported=true`), DCR, `authorization_code`, and `refresh_token`. Registration was not attempted. The Speakeasy AI Control Plane supports CIMD and should use it instead of DCR when both are advertised. [Pendo connection guide][connect] [OAuth capability reference][oauth-reference]

## Provider-side setup

### Enable read-only MCP access {#enable-read-only-mcp}

1. A Pendo subscription admin opens **Settings > Subscription settings**.
2. They select **AI access**.
3. They turn on **Pendo MCP server (read-only tools)**.
4. For a read-only deployment and verification, they leave **Pendo MCP server (write tools)** off.

The read-only toggle lets clients query and retrieve data. The write toggle enables actions such as creating feedback items. Pendo's overview confirms that the write setting is subscription-wide and that leaving it off prevents write-tool use regardless of a user's role. [Pendo connection guide][connect] [Pendo overview][overview]

## Authentication and permissions

- Authentication is per-user OAuth. Each person signs in with an existing Pendo account and approves access to the subscription. [Pendo connection guide][connect]
- Pendo's OAuth authorization inherits the user's Pendo role and permissions; MCP adds no permissions. [Pendo overview][overview]
- CIMD is advertised by all five regional authorization servers. No API key, client ID, client secret, callback URL, or manually entered scopes are required for this setup path. The consent screen presents the provider-defined authorization request.
- The authorization screen states how long access can remain active. The subscription admin manages the maximum session length at **Settings > Subscription settings > Security and privacy**. This is operational context, not required for first connection. [Pendo connection guide][connect]

## Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

- Add-server path: **Hosted remotely**, because the operator must paste the endpoint for the subscription's region.
- Remote URL: the endpoint selected at {#choose-pendo-region}.
- Identity: **User identity**.
- Probe outcome: all five endpoints returned 401 with a protected-resource metadata challenge; the discovered issuer matches each endpoint's regional host.

### Connect your credentials {#connect-speakeasy-credentials}

- Authentication option: per-user OAuth with CIMD.
- Registration: CIMD advertised; no client ID, secret, callback entry, or manual scope input. Successful interactive authorization was not tested because it requires a Pendo account in an enabled subscription.
- Availability: enable the server only after its matching credential is configured if creation leaves it disabled.
- Further reading: `https://support.pendo.io/hc/en-us/articles/51020341547419-Overview-of-the-Pendo-MCP-server`

### Verify the connection {#verify-connection}

Open the server's **Inspect** tab, connect the user's Pendo account if prompted, and confirm that the **Tools** list loads. This sends the MCP protocol's `tools/list` request and does not invoke a Pendo tool. It therefore does not create, update, or delete Pendo data. Do not invoke a tool for the setup check. The provider documentation distinguishes read-only and write tools, while the Speakeasy setup doctrine provides the **Inspect**, **Connect account**, and **Tools** flow. [Pendo tools][tools] [Speakeasy setup doctrine][speakeasy-setup]

## Open questions and limitations

- Interactive OAuth authorization was not performed because it requires access to a Pendo subscription where an admin has enabled MCP. Endpoint discovery and CIMD support were verified without registering a client.
- Pendo's public documentation is internally consistent about regional endpoints, admin enablement, per-user permissions, and read-only versus write controls. No contradiction was found.
- GRW-596 supplied the provider and requirements for region selection and a safe read-only connection check; it supplied no additional public URL or publishable private evidence.

## Provenance

All sources were observed on 2026-12-18.

- [Overview of the Pendo MCP server][overview] — official provider documentation; hosted service, capabilities, authentication, regional isolation, permission inheritance, subscription-wide enablement, and read/write controls.
- [Connect to the Pendo MCP server][connect] — official provider documentation; current admin console path, toggle labels, five regional URLs, OAuth, Streamable HTTP, and user authorization.
- [Pendo MCP tools for AI agents][tools] — official provider documentation; read-only and write-tool distinction.
- The five MCP endpoints and their OAuth discovery documents — live endpoint observations; 401 protected-resource challenges, regional issuers, PKCE S256, CIMD, DCR, authorization-code, and refresh-token support.
- [Speakeasy setup doctrine][speakeasy-setup] — custom remote, per-user identity, credential recovery, availability, and inspection controls.
- [Speakeasy OAuth capability reference][oauth-reference] — supported discovery, PKCE, CIMD, and registration behavior.
- GRW-596 operator context — requested Pendo, region selection, and a safe read-only connection check.

[overview]: https://support.pendo.io/hc/en-us/articles/51020341547419-Overview-of-the-Pendo-MCP-server
[connect]: https://support.pendo.io/hc/en-us/articles/41102236924955-Connect-to-the-Pendo-MCP-server
[tools]: https://support.pendo.io/hc/en-us/articles/42476316360731-Pendo-MCP-tools-for-AI-agents
[speakeasy-setup]: ../../doctrine/speakeasy-setup.md
[oauth-reference]: ../../doctrine/ai-control-plane-oauth.md
