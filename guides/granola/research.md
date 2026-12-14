---
research_version: 1
slug: granola
researched_at: "2026-12-14T04:11:57Z"
---

# Granola — Research Dossier

## Source ruling

Granola's official [Granola MCP](https://docs.granola.ai/help-center/sharing/integrations/mcp) documentation is the primary setup source. It publishes the hosted endpoint, account and plan behavior, individual sign-in flow, transport, and OAuth discovery requirement. Live observations of the MCP and OAuth discovery endpoints establish the authentication details. The provider's [MCP overview](https://www.granola.ai/mcp) corroborates that Granola connects meeting context to AI applications but does not add setup requirements.

The Speakeasy catalogue entry `ai.granola/mcp` establishes catalogue identity and the fixed hosted endpoint. `doctrine/speakeasy-setup.md` is the authority for Speakeasy-side labels and flow.

## Verified findings

### Hosted endpoint and transport

- Granola publishes `https://mcp.granola.ai/mcp` as the custom MCP connection URL and identifies it as Streamable HTTP. [Provider documentation]
- An unauthenticated POST to the endpoint returned `401 Unauthorized` with a Bearer challenge pointing to `https://mcp.granola.ai/.well-known/oauth-protected-resource`. The catalogue also declares the endpoint as Streamable HTTP. [Endpoint observation; catalogue]

### Account, access, and provider-side preparation

- Each person needs a Granola account with meeting notes and signs in as an individual Granola user. The Granola account can use a different email address from the MCP client. MCP does not support API keys or service accounts for the standard connection. [Provider documentation]
- No provider-side setup is required before adding the server. Granola does not instruct an administrator to create an OAuth application, copy credentials, or register a redirect URI for a standard OAuth connection. Its FAQ says the server uses Dynamic Client Registration so the MCP client registers automatically. [Provider documentation]
- MCP acts as the signed-in person and returns notes from that person's active workspace. Basic accounts can access personal and public notes from the last 30 days; transcript and write tools require a paid plan. Business accounts can access personal and public notes. Enterprise administrators control available note scopes and permissions. These are access conditions, not first-connection setup steps. [Provider documentation]

### OAuth discovery and automatic registration

- Protected-resource metadata names `https://mcp-auth.granola.ai` as the authorization server, advertises the `mcp` scope, and supports bearer tokens in the request header. [Protected-resource metadata]
- Authorization-server metadata publishes authorization, token, registration, revocation, introspection, device authorization, and JWKS endpoints. It supports authorization code and refresh token grants, requires PKCE `S256`, and advertises `client_id_metadata_document_supported: true`. [Authorization-server metadata]
- Registration choice: **Dynamic Client Registration (DCR)**. Granola documents DCR for standard OAuth connections, and its authorization-server metadata advertises a registration endpoint. Speakeasy can register the Client automatically, so the operator does not supply a client ID or secret. [Provider documentation; authorization-server metadata; Speakeasy doctrine]

### Speakeasy path

The selected path follows the current `doctrine/speakeasy-setup.md` skeleton:

#### Add the server in Speakeasy {#add-server-in-speakeasy}

1. Open **MCP Gateway > MCP**, select **Add new**, and choose **From the catalog**.
2. Search for **Granola**, open the entry for `https://mcp.granola.ai/mcp`, and select **Add**.
3. If an endpoint chooser appears, keep the documented hosted endpoint, then continue.
4. Keep **User identity** selected and add the server to the project. If the button says **Continue**, continue and then choose **Skip** on **Guardrails**.
5. If the server is added but disabled because identity setup did not finish, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project**, open **View server**.

The native catalogue includes the published `ai.granola/mcp` entry with the fixed hosted endpoint. **User identity** is required because each person signs in to their own Granola account. [Catalogue; provider documentation; Speakeasy doctrine]

#### Connect your credentials {#connect-speakeasy-credentials}

Automatic setup discovers authorization server `https://mcp-auth.granola.ai`, **Dynamic Client Registration (DCR)**, and the `mcp` resource scope; there is no client ID or secret to enter. If recovery is needed, use **Settings > Sign-in > Credentials**, match the Granola server, issuer, and **Dynamic Client Registration (DCR)** method, and keep or turn on the matching credential. A new credential uses **Each person's own account**, **Dynamic Client Registration (DCR)**, the documented issuer, and scope `mcp`. If the completed server remains disabled, use **Settings > General > Availability**, choose **Enabled**, save, and continue if prompted. [Protected-resource metadata; authorization-server metadata; Speakeasy doctrine]

The closing pointer sends readers to [Granola's MCP documentation](https://docs.granola.ai/help-center/sharing/integrations/mcp) for anything beyond setup, including billing, tool behavior, and limits. [Provider documentation; Speakeasy doctrine]

## Rendered-fact provenance

- `external.md` account requirement, active-workspace behavior, and first-use sign-in: provider documentation.
- `speakeasy.md` endpoint, individual sign-in behavior, and lack of manually supplied credentials: provider documentation plus endpoint observations.
- `speakeasy.md` catalogue identity: Speakeasy native catalogue entry `ai.granola/mcp`.
- `speakeasy.md` navigation, identity labels, automatic configuration, and disabled-state recovery: `doctrine/speakeasy-setup.md`.

## Sources

1. **Provider documentation:** [Granola MCP](https://docs.granola.ai/help-center/sharing/integrations/mcp), observed 2026-12-14.
2. **Provider overview:** [Granola MCP](https://www.granola.ai/mcp), observed 2026-12-14.
3. **MCP endpoint:** `https://mcp.granola.ai/mcp`, observed 2026-12-14.
4. **Protected-resource metadata:** `https://mcp.granola.ai/.well-known/oauth-protected-resource`, observed 2026-12-14.
5. **Authorization-server metadata:** `https://mcp-auth.granola.ai/.well-known/oauth-authorization-server`, observed 2026-12-14.
6. **Catalogue:** `ai.granola/mcp`, version `1.0.0`, read from the Speakeasy code-driven catalogue on 2026-12-14.
7. **Speakeasy doctrine:** `doctrine/speakeasy-setup.md`, read 2026-12-14.

## Research limitations and unverified claims

- No authenticated Granola account was available, so the sign-in and consent screens were not exercised.
- The guide was not walked through in a live Speakeasy environment.
- Enterprise-Managed Authorization is an optional alternative for eligible Enterprise workspaces, not part of the standard individual OAuth connection covered by this guide.
- The OAuth registration choice is based on live discovery metadata and Speakeasy doctrine; no registration request was submitted and no authenticated connection was completed.
