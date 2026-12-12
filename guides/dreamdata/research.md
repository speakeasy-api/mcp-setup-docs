---
research_version: 1
slug: dreamdata
researched_at: 2026-12-10T16:44:48Z
---

# Dreamdata — Research Dossier

## Server facts

- Dreamdata hosts one shared MCP endpoint for every account at `https://mcp.dreamdata.io/mcp`; users sign in with their normal Dreamdata login and do not need an account-specific URL. Dreamdata also surfaces the URL in **Data Platform > Data Access**, on the **MCP** tile. [Dreamdata MCP Server][dreamdata-docs]
- The endpoint uses Streamable HTTP. An unauthenticated JSON-RPC `initialize` POST returned HTTP 401 with a Bearer challenge whose `resource_metadata` value points to Dreamdata's protected-resource metadata. [MCP endpoint][mcp-endpoint] · [Protected-resource metadata][resource-metadata]
- The user must have a Dreamdata login and access to at least one Dreamdata account. If the MCP server is not enabled for the user, Dreamdata directs them to contact `mcp-feedback@dreamdata.io`. A user with several accounts can select among them after connecting; the URL does not change. [Dreamdata MCP Server][dreamdata-docs]
- Dreamdata requires OAuth 2.1 with SHA-256 PKCE. Clients without OAuth 2.1 and SHA-256 PKCE cannot connect. [Dreamdata MCP Server][dreamdata-docs]

## Credential flow

Dreamdata uses browser-based OAuth. Dreamdata advertises DCR, so the Speakeasy AI Control Plane can attempt automatic client registration; the admin does not create or copy a client ID or secret. Dreamdata restricts OAuth clients to an allowlist. Its public instructions say to email `mcp-feedback@dreamdata.io` if the client is not recognized during sign-in. [Dreamdata MCP Server][dreamdata-docs] · [Authorization-server metadata][authorization-metadata]

The OAuth probe observed the following on 2026-12-10:

| Field | Value |
| --- | --- |
| Protected-resource metadata | `https://mcp.dreamdata.io/.well-known/oauth-protected-resource/mcp` |
| Issuer | `https://authenticate.dreamdata.io/oauth/2.1` |
| Authorization endpoint | `https://authenticate.dreamdata.io/oauth/2.1/authorize` |
| Token endpoint | `https://authenticate.dreamdata.io/oauth/2.1/token` |
| Registration endpoint | `https://authenticate.dreamdata.io/oauth/2.1/register` |
| Grants | `authorization_code`, `refresh_token` |
| PKCE | `S256` |
| Token endpoint authentication | `client_secret_basic`, `client_secret_post`, `none` |
| CIMD | Not advertised |
| DCR | Advertised |

The protected-resource metadata advertises `read`, `reports:write`, `audiences:write`, `dashboards:write`, `configuration:write`, and `configuration:delete`. Dreamdata's authorization screen describes **Read Dreamdata Resources** as required and **Save Dreamdata Reports**, **Save Dreamdata Audiences**, and **Save Dreamdata Dashboards** as optional. The user grants only the optional capabilities they need. [Protected-resource metadata][resource-metadata] · [Dreamdata MCP Server][dreamdata-docs]

The probe establishes that DCR is advertised; it does not create a client. Dreamdata's public allowlist requirement means an unrecognized Speakeasy client may be refused during sign-in even when registration succeeds. Treat the published email address as conditional recovery after that error, not as an advance-approval requirement.

## Console walkthrough

Dreamdata requires no provider-side configuration before adding the server. The user signs in with a normal Dreamdata login during first use. If Dreamdata reports that the OAuth client is not recognized, email `mcp-feedback@dreamdata.io` to have it listed, then retry sign-in. Dreamdata publishes no request form, required email subject, or additional fields. [Dreamdata MCP Server][dreamdata-docs]

## Speakeasy setup

Use the catalog path because the operator context for GRW-561 reports Dreamdata present in the Speakeasy MCP catalog. The entry is a shared, non-tenanted remote and does not carry automatic-auth flags, so **Add to Project** initially selects **No Identity**. Select **User Identity** explicitly.

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**, then click **Add new** to open **Add MCP server**. Choose **From the catalog**. On the **MCP Catalog** page, find Dreamdata using **Search MCP servers...**, open its catalog entry, and click **Add**. In **Add to Project**, select **User Identity**, then click **Add to Project**. If **Guardrails** appears, finish it or click **Skip for now**. After **Server added successfully**, click **Configure MCP settings**. If identity still needs setup, the result instead reads **Added, but disabled until identity is set up.**; click **Finish setup** to open **Settings**.

Screenshot note: capture Dreamdata's **Add to Project** dialog with **User Identity** selected.

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find **Identity**. Select **User Identity**. Under **Choose an identity provider**, confirm that `https://authenticate.dreamdata.io/oauth/2.1` is selected; if needed, search for `authenticate.dreamdata.io` and choose the issuer ending in `/oauth/2.1`. Select **Auto-Configure**, which uses the advertised DCR endpoint, and click **Save**. There is no client ID or secret to paste.

If creation left the server **Disabled**, open **Settings > Danger Zone > Server Availability** and turn on **Enable MCP server**. The first time each person uses the server, Dreamdata opens in their browser. They sign in with a normal Dreamdata login, grant required **Read Dreamdata Resources**, and select optional save permissions only for the capabilities they need. If Dreamdata says the client is not recognized, email `mcp-feedback@dreamdata.io` to have it listed, then retry sign-in.

Screenshot note: capture **Settings > Identity** with **User Identity**, the Dreamdata issuer, and **Auto-Configure** selected.

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [Dreamdata's MCP documentation](https://developer.dreamdata.io/mcp/mcp-server).

This transclusion follows [the canonical setup doctrine](../../doctrine/speakeasy-setup.md). The OAuth client supports Dreamdata's authorization-code flow, refresh tokens, S256 PKCE, and advertised token authentication methods according to [the OAuth capability reference](../../doctrine/ai-control-plane-oauth.md).

## Research limitations and open questions

- Dreamdata does not publish whether the Speakeasy AI Control Plane is already on its OAuth client allowlist. The guide follows Dreamdata's documented recovery: contact Dreamdata only if sign-in says the client is not recognized.
- Dreamdata does not publish what information it needs to add a client to the allowlist beyond contacting `mcp-feedback@dreamdata.io`. The guide does not invent a subject line, redirect URI, or registration payload.
- Anonymous DCR was not attempted because a successful request would create a persistent OAuth client. The discovery endpoint advertises DCR, while Dreamdata separately documents an allowlist enforced when a client signs in.
- The catalogue-presence and missing automatic-auth-flag observations came from the GRW-561 operator context supplied for this guide, observed 2026-12-10. No private catalogue payload is reproduced.

## Provenance

All sources were observed on 2026-12-10.

- [Dreamdata MCP Server][dreamdata-docs] — provider documentation; server URL, account behavior, OAuth and PKCE requirements, allowlist contact, permissions, enablement recovery.
- [MCP endpoint][mcp-endpoint] — endpoint observation; HTTP 401 Bearer challenge and protected-resource metadata locator.
- [Protected-resource metadata][resource-metadata] — endpoint observation; resource URL, issuer, and scopes.
- [Authorization-server metadata][authorization-metadata] — endpoint observation; issuer, endpoints, grants, PKCE, token authentication methods, DCR, and absent CIMD flag.
- GRW-561 operator context — catalogue presence, shared non-tenanted URL, missing automatic-auth flags; no private catalogue content copied.
- [Speakeasy setup doctrine](../../doctrine/speakeasy-setup.md) — catalog and OAuth setup controls.
- [Speakeasy OAuth capability reference](../../doctrine/ai-control-plane-oauth.md) — supported client flow, PKCE, refresh, discovery, DCR, and token authentication methods.

[dreamdata-docs]: https://developer.dreamdata.io/mcp/mcp-server
[mcp-endpoint]: https://mcp.dreamdata.io/mcp
[resource-metadata]: https://mcp.dreamdata.io/.well-known/oauth-protected-resource/mcp
[authorization-metadata]: https://authenticate.dreamdata.io/.well-known/oauth-authorization-server/oauth/2.1
