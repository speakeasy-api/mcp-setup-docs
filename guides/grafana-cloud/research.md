# Grafana Cloud — Research Dossier

## Server facts

- Grafana's hosted Grafana Cloud MCP server is available at `https://mcp.grafana.com/mcp` over Streamable HTTP. Grafana explicitly says SSE is unsupported. [grafana-cloud-mcp]
- The hosted server works only with Grafana Cloud, not self-managed Grafana. It is part of Grafana Assistant. [grafana-cloud-mcp]
- The paired catalog entry in GRW-689 is expected to expose the one fixed hosted endpoint above. The guide therefore uses the catalog path and does not offer Grafana's optional stack-specific endpoint or `X-Grafana-URL` header. [grw-689]
- Access is user-scoped: the agent can reach only resources allowed by the signed-in person's existing Grafana permissions. [grafana-cloud-mcp] [grafana-assistant-mcp]

## Credential flow

- Authentication is OAuth 2.1 and each person authorizes with their own Grafana identity. No API token, client ID, or client secret is required for automatic registration. [grafana-cloud-mcp] [oauth-probe]
- An unauthenticated POST to the MCP endpoint returned `401` with `WWW-Authenticate: Bearer resource_metadata="https://mcp.grafana.com/.well-known/oauth-protected-resource/mcp"`. [oauth-probe]
- Protected-resource discovery names `https://mcp.grafana.com/mcp` as the authorization server. Its metadata advertises authorization endpoint `https://mcp.grafana.com/mcp/oauth/authorize`, token endpoint `https://mcp.grafana.com/mcp/oauth/token`, PKCE `S256`, authorization-code and refresh-token grants, CIMD, and DCR at `https://mcp.grafana.com/mcp/oauth/register`. Registration was not attempted. [oauth-probe]
- No OAuth scopes are required in the Control Plane credential. Grafana lets each person choose access level and tool areas on its consent page; client-requested area scopes are optional. [grafana-cloud-mcp]
- With the fixed endpoint and no stack header, authorization includes a stack-URL entry step before consent. Each person enters their Grafana Cloud stack URL when prompted. [grafana-cloud-mcp]
- On consent, users should grant the lowest access level and only the tool areas needed. Read-only use requires **Read access** while **Write access** and **Query any data source** remain cleared. Raw data-source queries can modify data if the data-source credentials permit it. [grafana-cloud-mcp]

## Console walkthrough

No provider-side credential or application setup is required before adding the server. Prerequisites are standing requirements rather than console steps:

- A hosted Grafana Cloud stack with Grafana Assistant available and its terms accepted. [grafana-cloud-mcp]
- Each connecting person needs **Assistant Cloud MCP User**, included by default with Grafana **Editor** or higher. Granting write access requires **Assistant Admin**, included by default with the organization **Admin** basic role. [grafana-assistant-mcp]

## Speakeasy setup

Values transcluded from `doctrine/speakeasy-setup.md`:

- Add path: catalog only (`speakeasy_add_server: catalog`), because GRW-689 pairs this guide with a fixed-endpoint catalog entry. [grw-689]
- Catalog name: Grafana Cloud.
- Remote URL: `https://mcp.grafana.com/mcp`.
- Authentication: per-user OAuth using **User identity** / **Each person's own account**.
- Authorization server: `https://mcp.grafana.com/mcp`.
- Registration: prefer **Client ID Metadata Document (CIMD)**; advertised DCR is also supported. No client ID, client secret, callback URL entry, or manually entered scope is required. [oauth-probe]
- First use: enter the Grafana Cloud stack URL, sign in, choose the least-privileged access level and tool areas, then select **Allow access**. [grafana-cloud-mcp]
- Further reading: `https://grafana.com/docs/grafana-cloud/ai-tools/mcp-servers/cloud-mcp/`.

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use the fixed catalog skeleton with the Grafana Cloud entry and `https://mcp.grafana.com/mcp`. Keep **User identity** selected. Automatic discovery should configure CIMD; if it does not, continue to credential recovery. [speakeasy-setup] [oauth-probe]

Screenshot note: the Grafana Cloud catalog entry in Add to Project with User identity selected.

Recovery: if identity setup did not finish, use **Finish setup** and configure the credential below.

### Connect your credentials {#connect-speakeasy-credentials}

Use the fixed per-user OAuth recovery skeleton. Match authorization server `https://mcp.grafana.com/mcp` and **Client ID Metadata Document (CIMD)**; DCR is an acceptable existing match. Leave scopes empty. No provider console values are copied into the Control Plane. [speakeasy-setup] [oauth-probe]

Screenshot note: Sign-in > Credentials showing the enabled Grafana Cloud CIMD credential, with account information redacted.

Recovery: turn on a matching disabled credential or add a CIMD credential from scratch. After credential setup, enable the server under **Settings > General > Availability** if necessary. [speakeasy-setup]

## Research limitations

- The Grafana documentation describes the browser authorization flow but does not publish the exact label for its stack-URL input. The setup guide therefore says to enter the stack URL when prompted without inventing a field label.
- The OAuth probe verified advertised CIMD and DCR support but did not register a test client.
- The paired catalog entry was not present on this documentation branch; its endpoint and name are taken from GRW-689 and must merge with the matching catalog change.

## Operator decisions

- Use the fixed shared endpoint from the paired catalog entry. Do not add the stack-specific endpoint as another remote because the catalog entry does not offer it.
- Leave OAuth scopes empty in the Control Plane. Grafana's browser consent provides the documented least-privilege controls.
- Treat Grafana Assistant availability, accepted terms, and roles as prerequisites, not provider setup steps.

## Provenance

- [grafana-cloud-mcp] Grafana Labs, [Grafana Cloud MCP server](https://grafana.com/docs/grafana-cloud/ai-tools/mcp-servers/cloud-mcp/) — observed `2026-12-17T15:02:20Z`. Backs the endpoint, transport, hosted-only limitation, prerequisites, OAuth flow, fixed-endpoint stack prompt, consent controls, and user-scoped access.
- [grafana-assistant-mcp] Grafana Labs, [Grafana Cloud MCP server for AI agents](https://grafana.com/docs/grafana-cloud/platform/grafana-assistant/configure/cloud-mcp/) — observed `2026-12-17T15:02:20Z`. Backs roles, permissions, least-privilege guidance, and connection management.
- [oauth-probe] `mise run probe-mcp-oauth -- https://mcp.grafana.com/mcp` — observed `2026-12-17T15:02:20Z`. Backs the challenge, PRM, issuer, OAuth endpoints, grants, PKCE, CIMD, and DCR advertisement.
- [grw-689] GRW-689 — observed `2026-12-17T15:02:20Z`. Backs the paired Grafana Cloud catalog and setup-guide work. No private ticket content is reproduced.
- [speakeasy-setup] `doctrine/speakeasy-setup.md` — observed `2026-12-17T15:02:20Z`. Backs current Control Plane labels, fixed anchors, add path, and credential recovery flow.
