---
research_version: 1
slug: alphaxiv
researched_at: "2026-12-15T06:04:13Z"
---

# alphaXiv — Research Dossier

## Source ruling

alphaXiv's official [MCP Server Documentation](https://www.alphaxiv.org/docs/mcp) is the primary setup source. It identifies the hosted endpoint, Streamable HTTP transport, OAuth sign-in, optional API-key alternative, and available paper research tools. alphaXiv's [Terms of Service](https://www.alphaxiv.org/terms) identifies alphaXiv Inc. as the service operator, confirming that this is the provider's server rather than a third-party arXiv integration. Live observations of the MCP and OAuth discovery endpoints establish the authentication details.

The paired Speakeasy catalogue entry `org.alphaxiv/mcp` establishes catalogue identity and the fixed hosted endpoint. `doctrine/speakeasy-setup.md` is the authority for Speakeasy-side labels and flow.

## Verified findings

### Hosted endpoint, ownership, and transport

- alphaXiv publishes `https://api.alphaxiv.org/mcp/v1` as its MCP endpoint. The documentation calls it the alphaXiv MCP server and says it provides programmatic access to alphaXiv's research corpus. [Provider documentation]
- alphaXiv Inc. operates the alphaXiv service. The MCP endpoint is on the provider's `alphaxiv.org` domain. [Provider terms; provider documentation]
- The endpoint uses stateless Streamable HTTP: clients send JSON-RPC requests with POST, responses arrive as server-sent event streams, and the server does not issue an `Mcp-Session-Id`. [Provider documentation]
- An unauthenticated POST returned `401 Unauthorized` with a Bearer challenge pointing to `https://api.alphaxiv.org/.well-known/oauth-protected-resource/mcp/v1`. [Endpoint observation]

### Account, access, and provider-side preparation

- Each person needs an alphaXiv account and signs in through the browser on first use. [Provider documentation]
- No provider-side setup is required for the interactive OAuth path. alphaXiv says the MCP client opens browser sign-in and refreshes tokens automatically, with no configuration needed. [Provider documentation]
- alphaXiv also supports API keys created under **Settings > MCP/API** for non-interactive clients. That alternative is not needed for the recommended individual OAuth connection in this guide. [Provider documentation]
- The server exposes read-only research tools as well as tools that can change a user's library or publish content. For a read-only paper lookup, `discover_papers` finds and ranks candidate papers for a research topic, and `get_paper_content` reads an arXiv or alphaXiv paper as text. [Provider documentation]

### OAuth discovery and automatic registration

- Protected-resource metadata names `https://api.alphaxiv.org/auth` as the authorization server and advertises the `email` and `profile` scopes. [Protected-resource metadata]
- Authorization-server metadata publishes authorization, token, registration, device authorization, and JWKS endpoints. It supports authorization code and refresh token grants and requires PKCE `S256`. [Authorization-server metadata]
- Registration choice: **Dynamic Client Registration (DCR)**. The authorization-server metadata advertises `https://api.alphaxiv.org/auth/oauth2/register` as its registration endpoint. Speakeasy can register the Client automatically, so the operator does not supply a client ID or secret. [Authorization-server metadata; Speakeasy doctrine]
- Client ID Metadata Documents (CIMD) are not advertised. [Authorization-server metadata]

### Speakeasy path

The selected path follows the current `doctrine/speakeasy-setup.md` skeleton:

#### Add the server in Speakeasy {#add-server-in-speakeasy}

1. Open **MCP Gateway > MCP**, select **Add new**, and choose **From the catalog**.
2. Search for **alphaXiv**, open the entry for `https://api.alphaxiv.org/mcp/v1`, and select **Add**.
3. If an endpoint chooser appears, keep the documented hosted endpoint, then continue.
4. Keep **User identity** selected and add the server to the project. If the button says **Continue**, continue and then choose **Skip** on **Guardrails**.
5. If the server is added but disabled because identity setup did not finish, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project**, open **View server**.

The paired native catalogue entry uses the fixed endpoint. **User identity** is required because each person signs in to their own alphaXiv account. [Catalogue; provider documentation; Speakeasy doctrine]

#### Connect your credentials {#connect-speakeasy-credentials}

Automatic setup discovers authorization server `https://api.alphaxiv.org/auth`, **Dynamic Client Registration (DCR)**, and the advertised `email` and `profile` scopes; there is no client ID or secret to enter. If recovery is needed, use **Settings > Sign-in > Credentials**, match the alphaXiv server, issuer, and **Dynamic Client Registration (DCR)** method, and keep or turn on the matching credential. A new credential uses **Each person's own account**, **Dynamic Client Registration (DCR)**, and the documented issuer. Leave **Scopes** empty so Speakeasy requests the scopes advertised by alphaXiv at sign-in instead of setting an issuer scope override. If the completed server remains disabled, use **Settings > General > Availability**, choose **Enabled**, save, and continue if prompted. [Protected-resource metadata; authorization-server metadata; Speakeasy doctrine; Speakeasy OAuth doctrine]

The closing pointer sends readers to [alphaXiv's MCP Server Documentation](https://www.alphaxiv.org/docs/mcp) for tool behavior, quotas, API-key use, and protocol details beyond setup. [Provider documentation; Speakeasy doctrine]

## Rendered-fact provenance

- `external.md` account requirement, lack of provider-side OAuth setup, and first-use sign-in: provider documentation.
- `speakeasy.md` endpoint, individual sign-in behavior, and lack of manually supplied OAuth credentials: provider documentation plus endpoint observations.
- `speakeasy.md` catalogue identity: paired Speakeasy native catalogue entry `org.alphaxiv/mcp`.
- `speakeasy.md` navigation, identity labels, automatic configuration, and disabled-state recovery: `doctrine/speakeasy-setup.md`.

## Sources

1. **Provider documentation:** [alphaXiv MCP Server Documentation](https://www.alphaxiv.org/docs/mcp), observed 2026-12-15.
2. **Provider terms:** [alphaXiv Terms of Service](https://www.alphaxiv.org/terms), observed 2026-12-15.
3. **MCP endpoint:** `https://api.alphaxiv.org/mcp/v1`, observed 2026-12-15.
4. **Protected-resource metadata:** `https://api.alphaxiv.org/.well-known/oauth-protected-resource/mcp/v1`, observed 2026-12-15.
5. **Authorization-server metadata:** `https://api.alphaxiv.org/.well-known/oauth-authorization-server/auth`, observed 2026-12-15.
6. **Catalogue:** paired entry `org.alphaxiv/mcp`, version `1.0.0`, read from the Speakeasy code-driven catalogue on 2026-12-15.
7. **Speakeasy doctrine:** `doctrine/speakeasy-setup.md`, read 2026-12-15.
8. **Speakeasy OAuth doctrine:** `doctrine/ai-control-plane-oauth.md`, read 2026-12-15.

## Research limitations and unverified claims

- No authenticated alphaXiv account was available, so the browser sign-in, consent screen, and authenticated tool list were not exercised.
- The guide was not walked through in a live Speakeasy environment.
- The OAuth registration choice is based on live discovery metadata and Speakeasy doctrine; no registration request was submitted and no authenticated connection was completed.
- Tool behavior and quotas were documented but not tested with an authenticated account.
