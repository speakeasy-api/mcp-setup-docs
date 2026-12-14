# Neon research dossier

Observed 2026-12-14. This dossier covers Neon's hosted MCP server. No credentials were available, no OAuth client was registered manually, and no authenticated Neon tool was called.

## Sources checked

- [Neon MCP Server overview](https://neon.com/docs/ai/neon-mcp-server) — official hosted endpoint, authentication, access controls, security guidance, tool categories, and retired transports.
- Unauthenticated protocol and OAuth discovery requests to the endpoint and metadata URLs recorded in `meta.yaml`.
- Neon's [brand page](https://neon.com/brand) — official square PNG logomark used by the paired catalogue entry.
- Git branches and open pull requests in both repositories were searched for Neon, `com.neon/mcp`, and `mcp.neon.tech`; no competing entry, guide, or active work was found.

## Established facts

- Neon's current hosted endpoint is `https://mcp.neon.tech/mcp` over Streamable HTTP. Its older `/sse` and `/message` endpoints and the local `@neondatabase/mcp-server-neon` package are retired.
- An unauthenticated request returned `401` and pointed to protected-resource metadata. The protected-resource metadata names `https://mcp.neon.tech` as its authorization server.
- Authorization-server metadata advertises authorization-code and refresh-token grants, S256 PKCE, dynamic client registration, and client ID metadata document support. `mise run catalogue:discover https://mcp.neon.tech/mcp` completed with `authSetup=dcr`, `supportsDcr=true`, and `supportsCimd=true`.
- OAuth opens Neon's browser authorization flow. Neon says users can choose read-only scope during that flow. No client ID, client secret, or API key is needed for this catalogue path.
- Neon also documents API-key bearer authentication for clients that configure headers. Speakeasy's catalogue path can use the discovered browser OAuth flow and does not need or request that broader credential path, so this guide does not instruct readers to create or paste an API key.
- The server grants broad database-management capabilities by default. Neon recommends it only for development and testing, never production databases, and advises using anonymized data, trusted users, and reviewed tool calls.
- Neon supports additional URL parameters for read-only, project-scoped, category-filtered, role-limited, and secret-limited connections. The fixed catalogue endpoint does not encode those optional restrictions. For the standard catalogue path, selecting read-only scope on Neon's authorization page prevents writes; each person's existing Neon access still determines which resources they can reach.
- Projects using Neon IP Allow must allow the two hosted MCP server addresses listed in Neon's documentation before database-facing tools can connect.
- `list_projects` is an authenticated read operation. Seeing a pre-existing disposable project in its result verifies an authenticated call without creating a project or modifying a database.
- OAuth discovery and a populated tool list prove protocol connectivity only. A successful `list_projects` result after browser sign-in is the required authenticated verification.

## Installation decisions

- Publish `com.neon/mcp` with the fixed hosted endpoint and automatic per-user browser OAuth registration.
- Use the standard catalogue Add flow. The endpoint is fixed, DCR and CIMD are advertised, and Neon requires no application registration or other mandatory vendor-side preparation. Neon's own authorization page provides the access choice, including read-only scope. A tailored wizard would repeat the standard sign-in flow without resolving an unguided required step.
- Require a disposable, non-production project with no sensitive data for verification. Sign in with a Neon account that can see that project, choose read-only scope, and call only `list_projects`.
- Do not call project-creation, SQL, migration, schema-change, branch-management, or other write-capable tools during verification.
- The catalogue documentation link must not merge until this guide is live.

## Speakeasy setup

Per-guide values: the shared, non-tenanted remote is `https://mcp.neon.tech/mcp`; `speakeasy_add_server: catalog` selects the catalogue-only path; authentication is per-user OAuth with dynamic client registration and **User Identity**; the issuer is `https://mcp.neon.tech`; the endpoint returned `401` with a protected-resource metadata challenge; the issuer advertises CIMD and DCR; no client ID, secret, or exact scope string is configured in Speakeasy; advertised registration and browser authorization remain unverified with credentials; further reading is `https://neon.com/docs/ai/neon-mcp-server`.

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**, then select **Add new** to open **Add MCP server**. Choose **From the catalog**, search for Neon on **MCP Catalog**, open the entry, and select **Add**. Under **Identity**, keep **User Identity** selected. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**. After **Added to your project**, select **View server**. If the server was added but kept disabled pending identity setup, select **Finish setup** instead. [Paired catalogue entry; AICP dashboard repository observation; `doctrine/speakeasy-setup.md`]

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy discovers issuer `https://mcp.neon.tech` and can dynamically register a client without a client ID, client secret, or configured scope string. For recovery, open **Settings > Sign-in > Credentials**. Keep an enabled matching Neon credential or use **Turn on** for a disabled match. Only select **Add credential** when a new one is needed. Choose **Each person's own account**, then **New from existing** for a verified matching sign-in or **New from scratch > Dynamic Client Registration (DCR)** otherwise. If identity setup leaves the server disabled, open **Settings > General > Availability**, select **Enabled**, **Save**, and **Continue** if prompted. The standard Add flow has no provider-wizard **Sign in ↗** action: open **Inspect** and, if prompted, select **Connect account** to start browser authorization. Neon's documentation confirms that authorization can choose read-only scope but does not document the current label or placement, so render “read-only scope or equivalent read-only option,” then return to **Inspect**. [OAuth metadata; AICP dashboard repository observation; Neon MCP Server overview; `doctrine/speakeasy-setup.md`]

### Verify the authenticated connection without changes {#verify-the-authenticated-connection-without-changes}

After sign-in, open the server's **Inspect** tab. Search the tool list for `list_projects`, select it, keep the **Run** tab open, and select **Execute tool** without running any other tool. Confirm that the successful result includes the pre-existing disposable project's expected name or ID. The Inspect tool list is protocol/tool-loading evidence only; a successful `list_projects` result is the authenticated verification. [AICP dashboard repository observation; Neon MCP Server overview]

## Rendered-fact provenance

- `external.md` account and disposable-project prerequisites, development-and-testing restriction, read-only authorization, per-user resource access, IP Allow note, and optional URL restrictions: Neon MCP Server overview.
- `speakeasy.md` catalogue-first add path, User Identity, Guardrails and completion controls, credential reuse and recovery, DCR selection, availability recovery, and **Inspect > Connect account** authorization: paired catalogue entry, AICP dashboard repository observation, and `doctrine/speakeasy-setup.md`.
- `speakeasy.md` read-only choice, **Inspect** tool runner, distinction between tool discovery and an authenticated tool call, `list_projects` verification, and prohibited write calls: Neon MCP Server overview and AICP dashboard repository observation.

## Open questions

None for first connection. The exact current label and placement of Neon's read-only authorization control were not authenticated; the provider documentation confirms the choice exists, so the guide uses a resilient equivalent-control hedge.

## Provenance

- `https://neon.com/docs/ai/neon-mcp-server` — observed `2026-12-14T01:05:42Z`; hosted endpoint, browser OAuth and API-key alternatives, read-only authorization, access controls, security guidance, IP Allow requirements, available tools, and retired transports.
- `https://mcp.neon.tech/mcp` — observed `2026-12-14T01:05:42Z`; hosted Streamable HTTP endpoint requiring OAuth.
- `https://mcp.neon.tech/.well-known/oauth-protected-resource/mcp` — observed `2026-12-14T01:05:42Z`; protected resource and authorization-server location.
- `https://mcp.neon.tech/.well-known/oauth-authorization-server` — observed `2026-12-14T01:05:42Z`; issuer, authorization and token endpoints, authorization-code and refresh-token grants, S256 PKCE, CIMD, and dynamic registration endpoint.
- Paired Speakeasy Neon catalogue entry — observed `2026-12-14T01:05:42Z`; catalogue identity, fixed remote, and catalogue-first Add path.
- AICP dashboard repository observation at `client/dashboard/src/pages/catalog/AddServerDialog.tsx`, `CatalogGuardrailsPhase.tsx`, `client/dashboard/src/pages/mcp/x/tabs/RemoteMcpToolsSection.tsx`, `client/dashboard/src/pages/mcp/inspect/InspectWorkbench.tsx`, `client/dashboard/src/pages/mcp/inspect/ToolRunPanel.tsx`, `client/dashboard/src/pages/mcp/x/tabs/settings/sections/authentication/CredentialsSection.tsx`, and `client/dashboard/src/pages/mcp/x/tabs/settings/sections/VisibilitySection.tsx` — observed `2026-12-14T01:05:42Z`; Add controls, Guardrails, completion states, **Inspect > Connect account** authorization, credential choices and reuse, availability recovery, and the **Inspect > Run > Execute tool** flow.
- `doctrine/speakeasy-setup.md` — observed `2026-12-14T01:05:42Z`; fixed setup anchors and identity mode.

## Human verification status

OAuth discovery and unauthenticated endpoint behavior were verified on 2026-12-14. Authenticated browser sign-in, the authorization page's current controls, tool discovery after sign-in, and the `list_projects` verification remain unverified because no Neon credentials were available. A person must complete those checks with a disposable non-production project and must not invoke write-capable tools.
