---
research_version: 1
slug: juicebox
researched_at: 2026-12-14T02:24:46Z
---

# Juicebox — Research Dossier

## Server facts

- Remote URL: `https://mcp.juicebox.ai/v1`.
- Transport: Streamable HTTP. Juicebox documents the fixed URL for MCP clients; a direct browser request is not expected to work.
- Authentication option documented by this guide: OAuth with Dynamic Client Registration (DCR). The remote's RFC 9728 protected-resource metadata names `https://mcp.juicebox.ai` as its authorization server. Its authorization-server metadata publishes authorization, token, registration, and revocation endpoints; supports authorization-code and refresh-token grants with S256 PKCE; and identifies public clients with token endpoint authentication method `none`. It does not advertise CIMD.
- The remote is a shared public URL, not a region-, instance-, or organization-specific URL.
- MCP is available on all paid Juicebox plans and is unavailable on the Free plan. Starter and Growth Admin and Licensed seats can use outreach analytics and create or manage agents when an Agent slot is available. Business Licensed and Admin seats additionally have candidate details and shortlist talent insights. Business Admin seats also have usage and project analytics. `search_shortlist`, `get_candidate_details`, and `get_project` require Business.
- An organization administrator can disable MCP for the organization under **Settings > Organization > Juicebox MCP > Allow MCP access**. Juicebox says this setting is on by default.
- The MCP connection can access only projects, searches, candidates, and other data the authorizing user can already access in Juicebox.

## Credential flow

No provider-side client ID, client secret, API key, callback registration, or issuer value must be collected for the selected path.

The Speakeasy AI Control Plane can discover OAuth from the remote:

1. An unauthenticated request to the remote returns an HTTP 401 challenge that points to Juicebox protected-resource metadata.
2. `https://mcp.juicebox.ai/.well-known/oauth-protected-resource/v1` identifies the remote resource and `https://mcp.juicebox.ai` authorization server.
3. `https://mcp.juicebox.ai/.well-known/oauth-authorization-server` publishes `https://mcp.juicebox.ai/api/oauth/register` as its DCR endpoint. It supports authorization-code and refresh-token grants, public clients, and S256 PKCE.
4. The Speakeasy AI Control Plane registers and retains the resulting OAuth client details automatically. There is no client ID or secret for the administrator to paste.
5. Each person authorizes separately. If they are not signed in, Juicebox asks them to sign in and then shows requested permissions. They select **Approve**. An organization that enforces SSO requires the person to authorize while signed in through SSO.

Juicebox says an approved connection remains signed in for 365 days. Refreshes during that period do not extend the deadline. If a client's registration is missing, Juicebox registers it again during sign-in.

## Console walkthrough

Juicebox requires no provider-side app registration or client credential. The reader needs a paid Juicebox account with an eligible seat, access to the intended recruiting data, and organization MCP access left on by an administrator. After the server is configured in the Speakeasy AI Control Plane, each person completes Juicebox's browser sign-in and approval flow when first asked.

There are no provider-side setup anchors in `external.md`; it states prerequisites and directs the reader to credential connection in `speakeasy.md`.

## Verification plan

Use Juicebox's `get_schema` analytics tool. Juicebox describes it as the catalog of tables, fields, and example questions the user is allowed to query and directs clients to call it first. Executing it is an authenticated, non-mutating check. A successful result containing the available analytics tables and fields verifies more than tool discovery alone. Do not use tools that create or modify candidates, tags, agents, shortlists, outreach, or sequences for verification.

## Speakeasy setup

Per-guide values for the canonical skeleton:

- Add-server path: catalogue only (`speakeasy_add_server: catalog`).
- Provider: Juicebox.
- Remote URL: `https://mcp.juicebox.ai/v1` (shared, not tenanted).
- Authentication option: per-user OAuth with Dynamic Client Registration; map it to **User identity** and **Each person's own account**.
- An unauthenticated MCP request returns HTTP 401 with a protected-resource metadata challenge. The metadata identifies issuer `https://mcp.juicebox.ai` and the authorization-server metadata advertises DCR at `https://mcp.juicebox.ai/api/oauth/register`. DCR is advertised and supported by Juicebox's documentation; no test client was registered.
- The authorization server requires no client ID or client secret from the administrator and uses a public client with PKCE S256.
- Advertised scopes: `analytics:read`, `agents:write`, `shortlist:write`, `candidates:write`, `tags:write`, `outreach:write`, and `sequences:write`. Juicebox says scopes not explicitly requested by the client appear as optional and are unchecked by default.
- Further reading: `https://docs.juicebox.ai/juicebox-mcp`.

Render the canonical catalogue path under `### Add the server in Speakeasy {#add-server-in-speakeasy}`: in the sidebar, under **MCP Gateway**, select **MCP**, then **Add new**. Choose **From the catalog**, search for Juicebox on **MCP Catalog**, open it, and select **Add**. Under **Identity**, select **User identity**. Select **Add to Project**; if the button says **Continue**, select it and then **Skip** on **Guardrails**. After **Added to your project**, select **View server**; if the server is disabled pending identity setup, select **Finish setup**. Explain that Speakeasy discovers the issuer and registers a public DCR client automatically.

Under `### Connect your credentials {#connect-speakeasy-credentials}`, say that successful installation normally configures the credential. For recovery, open **Settings > Sign-in > Credentials** and keep an enabled matching credential or use **Turn on** for a disabled match. If none exists, choose **Add credential**, **Each person's own account**, and **New from scratch**; confirm issuer `https://mcp.juicebox.ai` and DCR. If the server remains disabled after setup, open **Settings > General > Availability**, choose **Enabled**, select **Save**, and select **Continue** if prompted. Each person opens **Inspect**, selects **Connect account**, signs in through Juicebox, uses SSO if the organization enforces it, reviews requested permissions, selects **Approve**, and returns to **Inspect**. The **Connect account** and **Inspect** labels are verified in the dashboard source listed in Provenance.

Render the guide-specific verification under `### Verify the authenticated connection without changes {#verify-the-authenticated-connection-without-changes}`. In **Inspect**, select `get_schema`, open **Run**, and select **Execute tool**. Confirm that the result describes available analytics tables and fields. Do not use write-capable tools for verification. These labels were verified in the dashboard source listed in Provenance.

## Setup Guide instructions

The External Setup Guide must:

- State that MCP requires a paid plan and an Admin or Licensed seat.
- Summarize capability restrictions by plan and seat without implying that all paid seats expose every tool.
- Tell readers to have an administrator ensure **Allow MCP access** is on and that SSO-enforced organizations must authorize through SSO.
- State that no provider-side app or client credential is required.
- Link first sign-in to `speakeasy.md#connect-speakeasy-credentials`.

The Speakeasy Setup Guide must follow `doctrine/speakeasy-setup.md` for the catalogue install and credential steps. It must also:

- Explain that Speakeasy discovers OAuth and registers the client automatically.
- Tell each person to sign in to Juicebox when prompted, use SSO when enforced, review requested permissions, and select **Approve**.
- Verify the authenticated connection by executing `get_schema` and checking for available analytics tables and fields.
- Warn against write-capable tools during verification.
- End with a pointer to Juicebox's MCP documentation.

## Open questions

- The browser authorization was not completed end to end because it requires a Juicebox account. Juicebox's official setup guide documents the sign-in and **Approve** flow, and live OAuth discovery confirms the route through DCR.
- Juicebox publishes a detailed capability matrix but does not identify a harmless sample record that every eligible account will contain. `get_schema` avoids relying on account-specific recruiting records.

## Provenance

### Source inventory

- Juicebox documentation: `https://docs.juicebox.ai`. Used for the endpoint, authentication, DCR, plan and seat eligibility, first sign-in, access boundaries, and verification tool.
- Juicebox product site: `https://juicebox.ai`. Used to confirm the provider domain and official icon assets.
- Juicebox MCP host: `https://mcp.juicebox.ai`. Used for live endpoint and OAuth metadata observations. No registration request or authenticated action was made.

### Source records

- `https://docs.juicebox.ai/juicebox-mcp` — observed `2026-12-14T02:24:46Z`; **Set up your MCP client** documents `https://mcp.juicebox.ai/v1`, browser sign-in, and **Approve**; **Authentication** documents per-user OAuth, optional scopes, SSO behavior, 365-day authorization, and re-registration; **Permissions & access** documents paid-plan eligibility, the seat and capability matrix, organization disablement, and user access boundaries; **Tools > Analytics tools** documents `get_schema` as the schema catalog to call first.
- `https://mcp.juicebox.ai/v1` — observed `2026-12-14T02:24:46Z`; an unauthenticated MCP initialize request returned HTTP 401 and an OAuth protected-resource challenge.
- `https://mcp.juicebox.ai/.well-known/oauth-protected-resource/v1` — observed `2026-12-14T02:24:46Z`; resource identifier, authorization server, supported scopes, and bearer header method.
- `https://mcp.juicebox.ai/.well-known/oauth-authorization-server` — observed `2026-12-14T02:24:46Z`; issuer, OAuth endpoints, DCR endpoint, absence of CIMD, grants, public-client token authentication, PKCE method, and scopes.
- `https://juicebox.ai/` — observed `2026-12-14T02:24:46Z`; provider identity and official 290 by 290 PNG favicon used for the catalogue icon.
- `doctrine/speakeasy-setup.md` — observed `2026-12-14T02:24:46Z`; canonical Speakeasy catalogue, credential, and verification structure.
- Speakeasy AI Control Plane commit `85e9983b13006ddab3acd871284946e4a1da59ba` — observed `2026-12-14T02:24:46Z`; current **Inspect**, **Run**, **Execute tool**, and catalogue-search labels. Sources: `client/dashboard/src/components/mcp/mcpDetailNavItems.ts`, `client/dashboard/src/pages/mcp/inspect/InspectWorkbench.tsx`, `client/dashboard/src/pages/mcp/inspect/ToolRunPanel.tsx`, and `client/dashboard/src/pages/catalog/Catalog.tsx`.
