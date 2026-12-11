---
research_version: 1
slug: carta
researched_at: "2026-12-11T02:21:28Z"
---

# Carta — Research Dossier

## Source ruling

Carta's **Setting up Carta Plugins** guide is the primary source for the shared
hosted server, supported Carta product areas, account-based authorization, and
installation prerequisites. **Carta CRM MCP** supplies the CRM-specific tool
inventory and confirms the same endpoint. Live endpoint metadata supplies the
OAuth discovery facts.

## Server facts

- **Remote URL:** `https://mcp.app.carta.com/mcp`.
- **Transport:** Streamable HTTP. Carta's setup guide labels the direct
  connection transport **HTTP**, and the endpoint uses the current MCP HTTP
  request flow.
- **Scope:** this is one hosted Carta MCP server, not a CRM-only endpoint.
  Carta's plugin guide connects Carta Cap Table, Carta Investors, Carta CRM,
  and LPPA experiences to the Carta MCP server. Its direct Cap Table and
  Microsoft Copilot setup instructions use this exact URL. The CRM guide
  documents the CRM subset available from the same URL: contacts, companies,
  deals, fundraising opportunities, investors, fees, notes, tasks, investment
  committee work, themes, reports, email campaigns, and optional LP Discovery
  tools.
- **Tool availability:** tools and returned data depend on the Carta products
  enabled for the organization and the authorizing user's existing
  permissions. The CRM guide currently lists 208 generally available CRM
  tools and 21 additional Discovery catalogue tools when LP Discovery is
  enabled. These counts describe only the CRM surface and are not used as the
  catalogue description.
- **Authentication Option:** OAuth authorization code with PKCE `S256` and
  automatic client registration. The protected-resource metadata identifies
  `https://mcp.app.carta.com/` as the Authorization Server. Its metadata
  publishes authorization, token, registration, and revocation endpoints;
  authorization-code and refresh-token grants; and both DCR and client ID
  metadata document support.
- **Access model:** each person signs in with their own Carta account. Carta
  states that the login authenticates every request and that the server can
  access only data that account may already view. The authorization screen
  determines the Carta product permissions granted to the client.
- **Account requirement:** a user needs a Carta account with access to the
  Carta products and data they intend to use. No provider-side app or
  credential creation is required for clients that support automatic OAuth
  registration.
- **Product limitations:** some product areas have additional conditions. The
  plugin guide says LPPA requires an LPPA account linked to the same Carta user,
  uses the Fund Management permission, and is unavailable through the
  connector for EU-hosted LPPA customers. These are product-use limitations,
  not requirements for establishing the base MCP connection.
- **Speakeasy MCP Catalog:** a paired `com.carta/mcp` native catalogue entry is
  proposed with this guide, so the guide uses the catalogue add-server path.

## Credential flow

No Client ID, client secret, API key, callback URL, or provider-side app must
be collected for this path.

1. An unauthenticated initialize request returns `401` with a
   `WWW-Authenticate` challenge naming
   `https://mcp.app.carta.com/.well-known/oauth-protected-resource/mcp`.
2. The protected-resource metadata names
   `https://mcp.app.carta.com/` as the Authorization Server and advertises
   scopes for firms, companies, CRM, and holders.
3. Authorization-server metadata publishes
   `https://mcp.app.carta.com/register`, advertises
   `client_id_metadata_document_supported: true`, and requires PKCE `S256` for
   the authorization-code flow.
4. The Speakeasy AI Control Plane discovers the issuer and automatically
   configures a Client. The catalogue discovery command completed with
   `authSetup=dcr`, `supportsDcr=true`, and `supportsCimd=true`.
5. At first use, each person signs in to Carta and approves the permissions
   presented by Carta.

## Console walkthrough

There is no provider console walkthrough for the selected path. Before setup,
confirm that each intended user has a Carta account with access to the product
areas and data they need. If a product area does not appear after connection,
verify that the user's Carta account has that product and permission; for LPPA,
also verify the linked-account and Fund Management conditions in Carta's setup
guide.

## Speakeasy setup

- Remote URL: `https://mcp.app.carta.com/mcp` (shared public URL, not tenanted)
- `speakeasy_add_server`: `catalog`
- Catalogue entry: `com.carta/mcp`, title **Carta**
- Authentication Option: OAuth with dynamic registration (`oauth-dcr`)
- Identity mode: **User Identity**
- Issuer: `https://mcp.app.carta.com/`
- Registration choice: **Auto-Configure**. Both CIMD and DCR are advertised;
  neither registration path was exercised end to end, so the guide does not
  name a method and leaves the dashboard default in place.
- External credential fields: none
- Server Availability: if automatic identity setup cannot complete, the server
  remains **Disabled** until identity setup is saved and the server is enabled
- Further reading:
  `https://docs.carta.com/api-platform/guides/guides/claude-mcp-setup/`

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use the catalogue path in `doctrine/speakeasy-setup.md`: open **MCP**, select
**Add new**, choose **From the catalog**, find **Carta**, add it with **User
Identity**, and open its settings. Speakeasy discovers Carta's Authorization
Server and configures a Client automatically.

### Connect your credentials {#connect-speakeasy-credentials}

In **Settings > Identity**, confirm **User Identity** with the
`https://mcp.app.carta.com/` Authorization Server and **Auto-Configure**. Save
if setup was not completed during creation. If the server remains **Disabled**,
enable it under **Danger Zone > Server Availability**. Each person signs in to
Carta and approves Carta's authorization prompt at first use.

## Sources

- [Setting up Carta Plugins](https://docs.carta.com/api-platform/guides/guides/claude-mcp-setup/)
  — observed `2026-12-11`; shared Carta MCP server, product coverage, direct
  endpoint setup, account authorization, permissions, and LPPA conditions.
- [Carta CRM MCP](https://docs.carta.com/crm/guides/overview/carta-crm-mcp/)
  — observed `2026-12-11`; endpoint and CRM-specific tool inventory.
- `https://mcp.app.carta.com/mcp` — observed `2026-12-11`; `401` response and
  RFC 9728 resource metadata challenge.
- `https://mcp.app.carta.com/.well-known/oauth-protected-resource/mcp` —
  observed `2026-12-11`; resource identifier, Authorization Server, and scopes.
- `https://mcp.app.carta.com/.well-known/oauth-authorization-server` —
  observed `2026-12-11`; OAuth endpoints, DCR, CIMD, grants, and PKCE method.
- `doctrine/speakeasy-setup.md` — observed `2026-12-11`; canonical
  Speakeasy-side setup flow, labels, and anchors.
