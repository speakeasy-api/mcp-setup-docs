---
research_version: 1
slug: hackerrank
researched_at: "2026-12-16T05:12:30Z"
---

# HackerRank — Research Dossier

## Source ruling

HackerRank's official [HackerRank MCP](https://support.hackerrank.com/articles/8039945418-hackerrank-mcp) article is the primary setup source. It establishes the hosted endpoint, HTTP transport, OAuth sign-in, limited availability, account-plan restriction, and conflicting capability descriptions. Direct endpoint observation establishes the protected-resource and authorization-server metadata, scope, PKCE support, and dynamic client registration.

The paired Speakeasy catalogue entry establishes the catalogue-first install path. The paired guided setup wizard establishes the recommended guided path. `doctrine/speakeasy-setup.md` establishes the Speakeasy-side flow and fixed anchors.

## Server facts

- **Remote URL:** `https://www.hackerrank.com/work/mcp`. HackerRank identifies this as its hosted remote MCP server. [HackerRank MCP article]
- **Transport:** Streamable HTTP. HackerRank's documented CLI example uses `--transport http`, and the endpoint responds to the current HTTP MCP request flow. [HackerRank MCP article; endpoint observation]
- **Authentication:** OAuth 2.0 authorization-code flow. Each person signs in with their own HackerRank for Work account in a browser. There is no client ID or client secret for an administrator to create or paste. [HackerRank MCP article; authorization-server metadata]
- **OAuth discovery:** A POST to the remote returned HTTP 401 with a Bearer challenge pointing to `https://www.hackerrank.com/.well-known/oauth-protected-resource/work/mcp`. The protected-resource metadata names `https://www.hackerrank.com/work/oauth/mcp` as the authorization server and advertises the `mcp:hrw` scope. Authorization-server metadata publishes authorization, token, and registration endpoints, supports authorization code and refresh token grants, and advertises PKCE `S256`. [Protected-resource metadata; authorization-server metadata; endpoint observation]
- **Client registration:** Dynamic. The authorization metadata publishes `https://www.hackerrank.com/work/oauth/mcp/register` as its registration endpoint and `none` as its token endpoint authentication method. CIMD is not advertised. [Authorization-server metadata; endpoint observation]
- **Availability:** The feature is in limited availability. A customer must contact their HackerRank account manager to request access. HackerRank MCP is unavailable with self-service subscription plans. [HackerRank MCP article]
- **Capability boundary:** HackerRank's FAQ describes the server as read-only, while the same article lists Chakra operations including creating an AI interviewer and inviting candidates. Because the source conflicts, the setup guide does not make a blanket read-only claim. It limits the read-only statement to Speakeasy's connection test, which lists tools without invoking them, and directs administrators to review the tools available to their account before granting access. [HackerRank MCP article; Speakeasy setup doctrine]

## Credential flow

### Request HackerRank MCP access {#request-hackerrank-access}

1. Confirm the organization does not use a self-service subscription plan.
2. Contact the organization's HackerRank account manager and request access to HackerRank MCP.
3. Wait for HackerRank to confirm access before adding the server in Speakeasy.

HackerRank publishes no self-service enablement path and no exact confirmation screen or message. [HackerRank MCP article]

After access is enabled, Speakeasy discovers the OAuth metadata and dynamically registers a client for the `mcp:hrw` scope. Each person then signs in with their own HackerRank for Work account and completes HackerRank's authorization prompts. No administrator-created OAuth application, client ID, client secret, or callback URL is required. [HackerRank MCP article; protected-resource metadata; authorization-server metadata]

## Speakeasy path

- `speakeasy_add_server: catalog` selects the paired HackerRank catalogue entry at `https://www.hackerrank.com/work/mcp`. [Paired catalogue entry]
- The paired HackerRank setup wizard is the recommended path. It adds the catalogue entry with **User Identity**, dynamically registers the OAuth client, opens HackerRank sign-in, and tests the connection. The connection test loads the server's tool list and reports the tool count without invoking a HackerRank tool, so it is a read-only setup check. [Paired guided setup wizard; Speakeasy setup doctrine]
- For manual setup, add **HackerRank** from the MCP Catalog with **User Identity**. Speakeasy discovers `https://www.hackerrank.com/work/oauth/mcp`, and the credential uses **Dynamic Client Registration (DCR)**. There are no client credentials to paste. Each person signs in with their own HackerRank for Work account. [Authorization-server metadata; Speakeasy setup doctrine]

## Open questions

- HackerRank does not document the exact confirmation that limited-availability access has been enabled. The account manager must provide that confirmation.
- The public article simultaneously calls the server read-only and describes some Chakra actions. This setup guide does not attempt to resolve the conflict; administrators must review the tools available to their account before granting access.

## Provenance

- **HackerRank MCP article:** [HackerRank MCP](https://support.hackerrank.com/articles/8039945418-hackerrank-mcp), official HackerRank support documentation, observed 2026-12-16.
- **MCP endpoint observation:** `https://www.hackerrank.com/work/mcp`, official endpoint, observed 2026-12-16.
- **Protected-resource metadata:** `https://www.hackerrank.com/.well-known/oauth-protected-resource/work/mcp`, official endpoint, observed 2026-12-16.
- **Authorization-server metadata:** `https://www.hackerrank.com/.well-known/oauth-authorization-server/work/oauth/mcp`, official endpoint, observed 2026-12-16.
- **Paired catalogue entry:** HackerRank entry with remote `https://www.hackerrank.com/work/mcp`, paired AICP work for GRW-579, observed 2026-12-16.
- **Paired guided setup wizard:** HackerRank provider setup wizard, paired AICP work for GRW-579, observed 2026-12-16.
- **Speakeasy setup doctrine:** `doctrine/speakeasy-setup.md`, observed 2026-12-16.
