---
research_version: 1
slug: plain
researched_at: 2026-12-15T03:06:36Z
---

# Plain — Research Dossier

Status: complete

## Server facts

- Plain publishes a hosted Streamable HTTP MCP server at `https://mcp.plain.com/mcp`.
- The Speakeasy catalogue entry is `com.plain.mcp/plain`, titled **Plain**, and uses the same remote URL.
- An unauthenticated initialize request returned HTTP 401 and a `WWW-Authenticate` challenge pointing to `https://mcp.plain.com/.well-known/oauth-protected-resource/mcp`.
- Protected-resource metadata identifies `https://signin.auth.plain.com` as the authorization server and advertises the required `openid` and `offline_access` scopes.
- Authorization-server metadata advertises authorization-code and refresh-token grants, PKCE S256, Client ID Metadata Document support, and dynamic client registration at `https://signin.auth.plain.com/oauth2/register`.
- Plain requires an existing account and workspace. During browser sign-in, each person chooses a workspace that their account can access.
- The MCP server acts with the signed-in person's Plain role and permissions. Plain documents no separate MCP permission grant or minimum role for connection; the person's role must permit each tool action they intend to use.

## Credential flow

- Authentication is per-person OAuth. No administrator-created API key, client ID, client secret, or callback registration is required.
- Speakeasy discovers Plain's protected-resource and authorization-server metadata and registers the OAuth client automatically.
- The OAuth request must include the space-separated scopes `openid offline_access`. Plain says a token without both scopes receives `403 Forbidden` even if authorization otherwise completes.
- The first time each person uses the server, Plain opens in a browser. The person signs in with their existing Plain account and selects the intended workspace.

## Console walkthrough

No Plain administrator-console setup is required before connection.

### Confirm the Plain prerequisites {#confirm-plain-prerequisites}

- Confirm that the intended Plain workspace already exists.
- Confirm that each person has an existing Plain account with access to that workspace.
- Confirm that each person's Plain role permits the actions they intend to perform through the MCP server. Plain applies the same role and permissions to MCP tools that it applies in the web app.
- Screenshot exception: these are account and policy checks rather than one stable setup screen.

### Complete the first sign-in {#complete-first-sign-in}

- When the MCP client opens Plain in a browser, sign in with the existing Plain account and choose the intended workspace.
- A person whose account cannot access the intended workspace needs a Plain administrator to grant workspace access or adjust that person's role before retrying.
- Screenshot note: Plain's workspace chooser after account sign-in, with account and workspace details redacted.

### Verify the connected workspace {#verify-connected-workspace}

- Ask the connected client to call Plain's `getMyWorkspace` tool.
- Compare the returned workspace name and ID with the intended workspace. This is read-only: the tool retrieves the connected workspace identity and does not create, update, or delete Plain data.
- If the wrong workspace is returned, disconnect the Plain credential, reconnect it, and select the intended workspace during browser sign-in.
- Screenshot note: the client result from `getMyWorkspace`, with the workspace name and ID redacted.

## Speakeasy setup

- Add-server path: catalogue entry **Plain** (`com.plain.mcp/plain`).
- Identity: **User Identity**.
- Remote: `https://mcp.plain.com/mcp`, Streamable HTTP.
- Authentication: per-person OAuth with automatic client registration. No client ID or client secret is pasted.
- Authorization server: `https://signin.auth.plain.com`.
- Required scopes: `openid offline_access`.
- First use: each person signs in with an existing Plain account and chooses the intended workspace.
- Verification: call `getMyWorkspace` and compare its read-only result with the intended workspace.
- Further reading: `https://www.plain.com/docs/integrations/mcp-server.md`.

## Research limitations

- Plain does not document a minimum named workspace role solely for connecting the MCP server. It states that the signed-in person's existing role and permissions apply to every tool.
- Authenticated sign-in and `getMyWorkspace` were not run because they require a real Plain account and workspace.
- Live metadata advertised both CIMD and DCR. The repository probe recommended CIMD, while the existing catalogue entry records `supportsCimd: true`, `supportsDcr: true`, and `authSetup: dcr`; these facts agree, so no catalogue change is needed.

## Operator decisions

None.

## Provenance

- `https://www.plain.com/docs/integrations/mcp-server.md` (**MCP server**) — observed `2026-12-15T03:06:36Z`. Backs the hosted endpoint, remote HTTP transport, existing-account sign-in, workspace selection, required OAuth scopes, same-user permissions, and role enforcement.
- `https://www.plain.com/docs/getting-started.md` (**Set up Plain for a person**, especially **1. Check for an existing connection**, **2. Sign the person up and create a workspace**, and **4. Resume from current setup progress**) — observed `2026-12-15T03:06:36Z`. Backs the existing-workspace prerequisite and the read-only `getMyWorkspace` verification.
- `https://mcp.plain.com/mcp` — observed `2026-12-15T03:06:36Z`. An unauthenticated initialize request returned HTTP 401 with protected-resource metadata and required-scope parameters.
- `https://mcp.plain.com/.well-known/oauth-protected-resource/mcp` — observed `2026-12-15T03:06:36Z`. Backs the canonical resource URL, authorization server, bearer-header method, and `openid` and `offline_access` scopes.
- `https://signin.auth.plain.com/.well-known/oauth-authorization-server` — observed `2026-12-15T03:06:36Z`. Backs the issuer, authorization and token endpoints, authorization-code and refresh-token grants, PKCE S256, CIMD support, and dynamic registration endpoint.
- Speakeasy catalogue entry `com.plain.mcp/plain` at `2ab054b63442ce9be537b92af75dc3d73df8b727` — observed `2026-12-15T03:06:36Z`. Backs the published catalogue title, fixed Streamable HTTP remote, and CIMD and DCR support flags.
- `doctrine/speakeasy-setup.md` — observed `2026-12-15T03:06:36Z`. Backs the catalogue, credential recovery, availability, fixed anchors, and closing-pointer flow.
