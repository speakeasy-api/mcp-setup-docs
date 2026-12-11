---
research_version: 1
slug: vanta
researched_at: 2026-12-11T03:47:56Z
---

# Vanta — Research Dossier

## Server facts

- Vanta's hosted remote MCP server is in beta and available to all Vanta customers. Vanta publishes one fixed Streamable HTTP endpoint for each deployment region: United States at `https://mcp.vanta.com/mcp`, Europe at `https://mcp.eu.vanta.com/mcp`, and Australia at `https://mcp.aus.vanta.com/mcp`. A user must choose the endpoint matching their Vanta instance. [Vanta MCP server][vanta-mcp]
- The Vanta sign-in address identifies the deployment region: `app.vanta.com` is United States, `app.eu.vanta.com` is Europe, and `app.aus.vanta.com` is Australia. The organization's physical location does not determine its Vanta region. [Vanta EU and AUS regions][vanta-regions]
- Any active Vanta user can connect. The server acts with that person's existing Vanta permissions. Admins receive all MCP tools; non-Admin roles receive the same tools except for a small set Vanta restricts to Admins. [Vanta MCP server][vanta-mcp]
- Unauthenticated JSON-RPC requests to all three endpoints returned HTTP 401 Bearer challenges with the `mcp-api.all:write` scope and region-matching protected-resource metadata URLs. The endpoint probes identified Streamable HTTP and the same authorization server for every region. [US MCP endpoint][us-endpoint] · [EU MCP endpoint][eu-endpoint] · [Australia MCP endpoint][aus-endpoint]

## Credential flow

Vanta uses browser-based OAuth for each user; no API token, client ID, or client secret is created or copied. Vanta's documentation says the authorization page opens in the Vanta app and the user clicks **Allow**. The resulting access is limited by that user's Vanta role. [Vanta MCP server][vanta-mcp]

OAuth discovery was independently probed for every documented regional endpoint:

- Each endpoint's RFC 9728 protected-resource metadata points to `https://api.vanta.com/mcp` as its authorization server and advertises `mcp-api.all:write`.
- Authorization-server metadata at `https://api.vanta.com/.well-known/oauth-authorization-server/mcp` reports issuer `https://api.vanta.com/mcp`, authorization endpoint `https://api.vanta.com/oauth/authorize`, token endpoint `https://api.vanta.com/oauth/token`, authorization-code and refresh-token grants, and S256 PKCE.
- Client ID Metadata Documents are not advertised. Dynamic Client Registration is advertised at `https://api.vanta.com/oauth/register`. Therefore `client_registration` is `dynamic`, and Speakeasy can use **Auto-Configure** without a pre-created OAuth application.

No provider-side setup is needed beyond having an active Vanta account. This is the generic DCR sign-in path, so there is no vendor-specific guided setup section.

## Console walkthrough

There is no provider-console credential walkthrough. The reader identifies the Vanta deployment region from the address used to sign in: `app.vanta.com` for United States, `app.eu.vanta.com` for Europe, or `app.aus.vanta.com` for Australia. The organization's physical location does not determine the region. Vanta does not document a separate MCP enablement switch or administrator-only activation step. [Vanta EU and AUS regions][vanta-regions] · [Vanta MCP server][vanta-mcp]

## Speakeasy setup

The paired catalogue work for GRW-564 provides one Vanta entry with the three fixed endpoints. Set `speakeasy_add_server: catalog`. In the catalogue install flow, select only the endpoint matching the organization's Vanta region:

- United States: `https://mcp.vanta.com/mcp`
- Europe: `https://mcp.eu.vanta.com/mcp`
- Australia: `https://mcp.aus.vanta.com/mcp`

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane, open **MCP Gateway > MCP**, click **Add new**, choose **From the catalog**, search for Vanta, and open its entry. Select only the endpoint matching the Vanta sign-in address: `app.vanta.com` uses the United States endpoint, `app.eu.vanta.com` uses the Europe endpoint, and `app.aus.vanta.com` uses the Australia endpoint. Keep or change its **Server name**, and click **Continue**. In **Add to Project**, select **User Identity**, then add it to the project. Complete or skip the optional **Guardrails** step. When the success message appears, open the MCP settings. If the result says identity must be set up, choose **Finish setup**.

Screenshot note: capture the Vanta endpoint-selection screen with the region-matching endpoint selected and the other endpoints cleared; do not include tenant information.

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find **Identity**. Select **User Identity**. Under **Choose an identity provider**, confirm that `https://api.vanta.com/mcp` is selected; if needed, search for `api.vanta.com` and choose the issuer ending in `/mcp`. Select **Auto-Configure**, which uses Vanta's advertised DCR endpoint, and click **Save**. There is no client ID or secret to enter.

If creation left the server **Disabled**, open **Settings > Danger Zone > Server Availability** and turn on **Enable MCP server**. The first time each person uses Vanta through the gateway, Vanta opens in their browser. They sign in with an active Vanta account and click **Allow**. Their available tools follow their existing Vanta role.

Screenshot note: capture **Settings > Identity** with **User Identity**, the Vanta issuer, and **Auto-Configure** selected; redact user and tenant information.

This guide covers setup only. For current availability, permissions, capabilities, and troubleshooting, see [Vanta's MCP documentation][vanta-mcp].

This transclusion follows [the canonical setup doctrine](../../doctrine/speakeasy-setup.md). The OAuth client supports Vanta's authorization-code flow, refresh tokens, S256 PKCE, and DCR according to [the OAuth capability reference](../../doctrine/ai-control-plane-oauth.md).

## Research limitations and open questions

- The paired catalogue entry is not yet merged. This guide depends on that entry exposing all three documented endpoints in one Vanta catalogue record; the guide and catalogue work must merge together, with the catalogue change first if they cannot merge simultaneously.
- Anonymous DCR was not submitted because a successful request would create a persistent OAuth client. The public authorization-server metadata advertises DCR, and all three endpoint probes resolve to it.
- Sign-in was not completed because no Vanta credentials were available. The **Allow** action and role behavior come from Vanta's public documentation.

## Provenance

All sources were observed on 2026-12-11.

- [Vanta Developer Hub index][vanta-index] — official documentation inventory locating the MCP documentation and quickstart.
- [Vanta MCP server][vanta-mcp] — official provider documentation; beta availability, all three regional URLs, active-user prerequisite, OAuth authorization action, and role-based permissions.
- [Vanta EU and AUS regions][vanta-regions] — official provider documentation; maps Vanta sign-in addresses to deployment regions and states that physical location does not determine the region.
- [Remediate a failing test with Vanta MCP][vanta-quickstart] — official provider quickstart; confirms the hosted server, OAuth sign-in, and role-limited actions.
- [US MCP endpoint][us-endpoint] and [US protected-resource metadata][us-prm] — live endpoint observations; HTTP 401 challenge, scope, protected-resource metadata, and authorization-server locator.
- [EU MCP endpoint][eu-endpoint] and [EU protected-resource metadata][eu-prm] — live endpoint observations; HTTP 401 challenge, scope, protected-resource metadata, and authorization-server locator.
- [Australia MCP endpoint][aus-endpoint] and [Australia protected-resource metadata][aus-prm] — live endpoint observations; HTTP 401 challenge, scope, protected-resource metadata, and authorization-server locator.
- [Authorization-server metadata][authorization-metadata] — live endpoint observation; issuer, OAuth endpoints, grants, S256 PKCE, DCR, and absent CIMD support.
- GRW-564 operator context — paired catalogue-entry requirement and `speakeasy_add_server: catalog`; no private catalogue content copied.
- [Speakeasy setup doctrine](../../doctrine/speakeasy-setup.md) — catalogue and OAuth setup controls.
- [Speakeasy OAuth capability reference](../../doctrine/ai-control-plane-oauth.md) — supported client flow, PKCE, refresh, discovery, and DCR.

[vanta-index]: https://developer.vanta.com/llms.txt
[vanta-mcp]: https://developer.vanta.com/docs/vanta-mcp
[vanta-regions]: https://help.vanta.com/en/articles/14667543-vanta-eu-and-aus-regions-sign-in-integrations-and-data-residency
[vanta-quickstart]: https://developer.vanta.com/docs/quickstart/remediate-with-mcp
[us-endpoint]: https://mcp.vanta.com/mcp
[us-prm]: https://mcp.vanta.com/.well-known/oauth-protected-resource
[eu-endpoint]: https://mcp.eu.vanta.com/mcp
[eu-prm]: https://mcp.eu.vanta.com/.well-known/oauth-protected-resource
[aus-endpoint]: https://mcp.aus.vanta.com/mcp
[aus-prm]: https://mcp.aus.vanta.com/.well-known/oauth-protected-resource
[authorization-metadata]: https://api.vanta.com/.well-known/oauth-authorization-server/mcp
