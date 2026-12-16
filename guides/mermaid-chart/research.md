---
research_version: 1
slug: mermaid-chart
researched_at: "2026-12-16T05:24:02Z"
---

# Mermaid Chart — Research Dossier

## Source ruling

Mermaid Chart's official [Mermaid MCP Server](https://mermaid.ai/docs/ai/mcp-server) documentation is the primary source. It identifies Mermaid Chart as the provider, publishes the hosted HTTP and SSE endpoints, requires a Mermaid account, and documents OAuth 2.1 with Dynamic Client Registration (DCR). Live observations of the HTTP endpoint and its OAuth metadata establish the protected resource, authorization server, and successful registration discovery path.

The issue's endpoint, `https://mcp.mermaid.ai/mcp`, matches the HTTP endpoint in the provider documentation. This is direct provider evidence rather than a directory listing.

## Connection facts

- The preferred remote is `https://mcp.mermaid.ai/mcp` over Streamable HTTP.
- Mermaid Chart also documents the legacy-compatible SSE remote `https://mcp.mermaid.ai/sse`.
- Every tool call requires authentication with a Mermaid account. Mermaid Chart states that a free Basic account is sufficient.
- The HTTP remote returns a Bearer challenge that points to `https://mcp.mermaid.ai/.well-known/oauth-protected-resource/mcp`.
- The protected-resource metadata identifies `https://mcp.mermaid.ai/mcp` as the resource and `https://ummcsnegloedxcrwlucz.supabase.co/auth/v1` as its authorization server.
- Authorization-server discovery advertises a dynamic client registration endpoint. The read-only catalogue discovery check completed with `authSetup=dcr` and `supportsDcr=true` for the HTTP remote.
- The same combined check reported partial discovery for the SSE remote. The catalogue therefore publishes only the HTTP remote and includes its complete DCR discovery fields.
- No client ID, client secret, API key, or provider-side application registration is required for the standard OAuth flow.
- Each person signs in with their own Mermaid account when first using the server.

## Tool and access facts

The provider documentation lists tools for validating and rendering Mermaid syntax, generating titles and summaries, and listing, creating, retrieving, and updating diagrams in Mermaid Chart projects. A user's account access governs the projects and diagrams available to those tools.

## Speakeasy setup implications

- Add the fixed HTTP remote from the Speakeasy catalog and keep **User identity** selected.
- Speakeasy can discover the authorization server and use DCR. There are no credentials to copy into Speakeasy.
- The provider also documents the SSE endpoint, but it is not included in the catalogue because its discovery does not describe that endpoint. The guide uses the catalogued HTTP endpoint, whose OAuth discovery completed.
- No vendor-specific setup wizard is needed: there are no provider-side steps before sign-in, and the generic catalog flow handles DCR.

## Provenance

- [Mermaid MCP Server](https://mermaid.ai/docs/ai/mcp-server), official provider documentation, observed 2026-12-16.
- `https://mcp.mermaid.ai/mcp`, endpoint challenge observation, observed 2026-12-16.
- `https://mcp.mermaid.ai/.well-known/oauth-protected-resource/mcp`, protected-resource metadata, observed 2026-12-16.
- `https://ummcsnegloedxcrwlucz.supabase.co/auth/v1/.well-known/oauth-authorization-server`, authorization-server metadata, observed 2026-12-16.
- `mise run catalogue:discover https://mcp.mermaid.ai/mcp`, read-only discovery observation, observed 2026-12-16.
- `mise run catalogue:discover https://mcp.mermaid.ai/mcp https://mcp.mermaid.ai/sse`, read-only combined discovery observation, observed 2026-12-16.
- `doctrine/speakeasy-setup.md`, Speakeasy installation doctrine, observed 2026-12-16.

## Open questions and limits

- No authenticated sign-in or tool call was performed. Provider documentation and read-only discovery establish the setup path without creating an OAuth client or changing provider data.
- The SSE remote does not complete the same discovery check as the HTTP remote. It remains documented in this dossier and guide metadata as a vendor option, but it is not included in the catalogue or recommended setup path.
