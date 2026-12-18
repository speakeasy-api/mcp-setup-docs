---
research_version: 1
slug: gem
researched_at: 2026-12-18T00:00:00Z
---

# Gem — Research Dossier

## Server facts

- Gem operates GeMCP at the single shared endpoint `https://mcp.gem.com/mcp`. Gem tells every supported MCP client to use that URL. The paired Speakeasy catalogue entry is `com.gem/mcp` and offers this one Streamable HTTP remote. [Setup documentation; paired catalogue entry]
- GeMCP connects an MCP-compatible AI assistant to the Gem data and tools available to the person who signs in. Each person authenticates through an individual OAuth grant. GeMCP uses that person's existing Gem permissions and the organization's product access; it does not create a separate MCP permission model. [Setup documentation; FAQ; legal and security FAQ]
- Each connecting person needs a Gem account, an MCP-compatible client, organizational permission to connect the selected third-party AI tool to Gem data, and access to the Gem records or product areas they intend to use. A Gem administrator can turn MCP access on or off in **Team Settings**. [Setup documentation; FAQ; legal and security FAQ]
- GeMCP is not globally read-only. Gem documents limited write actions where the corresponding tools are enabled and the signed-in user has permission, including adding notes or working with supported dashboard objects. The current tools can change over time. [FAQ]
- Gem recommends asking the connected client `What tools are available?` to inspect current tool availability. Use that question as the first-connection check without requesting any Gem action. Client behavior for natural-language prompts can vary, so the guide does not claim that the prompt is categorically unable to invoke a tool or modify data. Do not use `submit_mcp_feedback` for verification because Gem documents that tool as sending a report to Gem. [FAQ; legal and security FAQ]

## Credential flow

Use per-person OAuth with Dynamic Client Registration (DCR). No provider-side OAuth application, client ID, client secret, API key, or callback configuration is required.

On 2026-12-18, an unauthenticated MCP `initialize` request returned HTTP 401 with a Bearer challenge whose `resource_metadata` value was `https://mcp.gem.com/.well-known/oauth-protected-resource`. Endpoint and metadata probes established:

| Field | Value |
| --- | --- |
| MCP resource | `https://mcp.gem.com/mcp` |
| Protected-resource metadata | `https://mcp.gem.com/.well-known/oauth-protected-resource` |
| Authorization server / issuer | `https://www.gem.com` |
| Authorization-server metadata | `https://www.gem.com/.well-known/oauth-authorization-server` |
| Authorization endpoint | `https://www.gem.com/oauth/mcp/authorize` |
| Token endpoint | `https://www.gem.com/oauth/mcp/token` |
| Registration endpoint | `https://www.gem.com/oauth/mcp/register` |
| Grants | `authorization_code`, `refresh_token` |
| PKCE | `S256` |
| Token endpoint authentication | `none` only |
| Advertised scopes | `openid email profile` |

The authorization-server metadata advertises DCR and lists only `none` in `token_endpoint_auth_methods_supported`. It does not advertise `client_secret_basic`, `client_secret_post`, or another confidential-client method. Therefore the compatible setup is DCR as a public client. Do not configure a confidential client, paste a client secret, or select a client-secret token authentication method. [Authorization-server metadata]

The authorization server supports authorization code and refresh token grants with PKCE S256. Speakeasy supports public DCR clients, PKCE S256, and per-person OAuth. Leave the manual **Scopes** override empty so the Control Plane uses its discovered/default scope selection. Gem advertises `openid email profile`, and the Control Plane may supplement its request with `offline_access`; the guide does not promise an exact transmitted scope set. [Authorization-server metadata; Speakeasy OAuth doctrine]

## Console walkthrough

### Confirm GeMCP access {#confirm-gemcp-access}

- Sign in to the Gem account that should be connected. If the person uses more than one Gem instance, confirm the intended account is active before authorization. When Gem's authorization screen asks, choose the access level the organization has approved for the connected AI tool.
- Confirm that the organization permits the selected third-party AI tool to connect to Gem data and that the person can access the Gem records and product areas they intend to use.
- If MCP access is disabled, ask a Gem administrator to open **Team Settings** and turn on MCP access before retrying.
- Screenshot note: Gem **Team Settings** showing MCP access enabled, with organization and account details redacted.

### Verify the available tools {#verify-gem-tools}

- After the credential is connected, ask the client: `What tools are available?`
- Confirm that it returns or summarizes a GeMCP tool list. Available tools vary with Gem's current server implementation, the organization's enabled products, and the signed-in person's permissions, so the guide must not promise a fixed tool count or fixed names.
- Use this question to inspect availability without requesting any Gem action. Because natural-language client behavior can vary, do not rely on the prompt as a guarantee that no tool can be invoked.
- Do not call `submit_mcp_feedback` as a test; that tool submits a report to Gem.
- If no Gem tools appear, confirm the correct Gem account was used, the user can access the expected Gem data, and the organization permits MCP and the selected AI tool. Disconnect and reconnect to change Gem accounts.
- Screenshot note: the connected client's GeMCP tool list, with candidate, organization, and account details redacted.

## Speakeasy setup

- Add-server path: catalogue entry **Gem** (`com.gem/mcp`).
- Identity: **User identity**.
- Remote: `https://mcp.gem.com/mcp`, Streamable HTTP.
- Authentication: **Each person's own account** with **Dynamic Client Registration (DCR)**.
- Authorization server: `https://www.gem.com`.
- Client type: public; token endpoint authentication method `none`; no client ID or client secret is entered.
- Scopes: leave the override empty so the Control Plane uses its discovered/default scope selection; it may supplement Gem's advertised scopes with `offline_access`.
- First use: each person signs in to the intended Gem account and chooses the organization-approved access level on Gem's authorization screen.
- Verification: ask `What tools are available?` to inspect availability without requesting a Gem action.
- Further reading: `https://help.gem.com/databases/gem-help-center/getting-started-with-gemcp`.

## Research limitations

- No authenticated Gem account was available for this run, so the browser authorization screens, organization-specific Gem permissions, and authenticated tool list were not exercised.
- The available GeMCP tools are intentionally not enumerated because Gem says they can change and depend on user permissions and enabled products.
- The paired `com.gem/mcp` catalogue entry was supplied with this guide assignment. The guide uses exactly its fixed endpoint and DCR sign-in path.

## Operator decisions

None.

## Provenance

1. **Setup documentation:** [Set up GeMCP](https://help.gem.com/databases/gem-help-center/getting-started-with-gemcp), observed 2026-12-18. Backs the fixed endpoint, account and client requirements, organization approval, existing-permission behavior, per-person authorization, choosing the organization-approved access level, administrator MCP control under **Team Settings**, and account reconnection guidance.
2. **FAQ:** [GeMCP FAQs and troubleshooting](https://help.gem.com/databases/gem-help-center/gemcp-faq-and-troubleshooting), observed 2026-12-18. Backs prerequisites, permission and product-access enforcement, changing tool availability, limited write actions, troubleshooting, and the recommendation to ask what tools are available.
3. **Prompt examples:** [GeMCP prompt examples and use cases](https://help.gem.com/databases/gem-help-center/gemcp-prompt-examples-and-use-cases), observed 2026-12-18. Backs supported read and write use cases and the requirement that prompts operate only on Gem data available to the signed-in user.
4. **Legal and security FAQ:** [GeMCP legal and security questions](https://help.gem.com/databases/gem-help-center/gemcp-legal-and-security-faqs), observed 2026-12-18. Backs individual OAuth grants, existing Gem permissions, organization approval, support for compliant MCP clients, and the behavior of `submit_mcp_feedback`.
5. **MCP endpoint:** `https://mcp.gem.com/mcp`, observed 2026-12-18. Backs the OAuth challenge and protected-resource metadata discovery.
6. **Protected-resource metadata:** `https://mcp.gem.com/.well-known/oauth-protected-resource`, observed 2026-12-18. Backs the canonical resource and authorization server.
7. **Authorization-server metadata:** `https://www.gem.com/.well-known/oauth-authorization-server`, observed 2026-12-18. Backs the issuer, authorization endpoint, token endpoint, DCR endpoint, authorization code and refresh token grants, PKCE S256, the sole advertised token endpoint authentication method `none`, and `openid email profile` scopes.
9. **Paired catalogue entry:** `com.gem/mcp`, observed 2026-12-18. Backs the catalogue title, fixed Streamable HTTP endpoint, and DCR setup path.
10. **Speakeasy setup doctrine:** `doctrine/speakeasy-setup.md`, observed 2026-12-18. Backs the catalogue add flow, credential recovery, availability recovery, fixed Speakeasy anchors, and closing documentation pointer.
11. **Speakeasy OAuth doctrine:** `doctrine/ai-control-plane-oauth.md`, observed 2026-12-18. Backs Speakeasy support for public DCR clients, PKCE S256, refresh tokens, per-person OAuth, and advertised-scope discovery.
