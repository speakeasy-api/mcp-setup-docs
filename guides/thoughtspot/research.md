---
provider: ThoughtSpot
slug: thoughtspot
observed_at: 2026-12-18T02:48:54Z
---

# ThoughtSpot — Research Dossier

## Source ruling

ThoughtSpot's developer documentation, public OAuth client-registration form, authorization-server metadata, and official MCP Server repository are authoritative for the hosted endpoint, application requirements, OAuth behavior, registration fields, and user permissions. The repository's `server.json` establishes the registry transport and endpoint. Live endpoint observations establish both the supported manual OAuth path and the automatic-discovery limitation. Speakeasy dashboard labels and the catalogue-only path come from `doctrine/speakeasy-setup.md`, current product-source precedent, and the paired GRW-597 catalogue decision.

No commercial edition or plan requirement is claimed because the official sources do not name one.

## Server facts

- The catalogue uses the fixed streamable-HTTP endpoint `https://agent.thoughtspot.app/mcp`. ThoughtSpot also documents versioned, SSE, and bearer-token variants, but they are not included in this catalogue entry or guide. [ThoughtSpot Connecting MCP Server to clients, Connecting clients that support remote MCP servers; `server.json`; observed 2026-12-18]
- The hosted endpoint uses per-user OAuth. ThoughtSpot documents automatic Dynamic Client Registration (DCR) for compatible clients and manual registration at `https://agent.thoughtspot.app/clients` for clients that do not support DCR or require static credentials. [ThoughtSpot Connecting MCP Server to clients, OAuth client registration; MCP Server README, Manual client registration; observed 2026-12-18]
- The public registration form currently exposes **Client Name**, **ThoughtSpot Instance URL (Optional)**, **Redirect URIs**, **Token Endpoint Auth Method**, **Scope (Optional)**, **Grant Types**, and **Response Types**. Generated **OAuth Client ID** and **OAuth Client Secret** values are displayed only once. [ThoughtSpot MCP OAuth Client Registration form; MCP Server README, Manual client registration; observed 2026-12-18]
- The authorization-server metadata orders supported token endpoint authentication methods as `client_secret_basic`, `client_secret_post`, and `none`; supports grants `authorization_code` and `refresh_token`; supports response type `code`; and advertises PKCE methods `plain` and `S256`. The registration form defaults to the first advertised token method, `client_secret_basic`. [authorization-server metadata; registration-form source; observed 2026-12-18]
- A ThoughtSpot application instance must run `10.11.0.cl` or later. Spotter 3 capabilities require `26.2.0.cl` or later. [ThoughtSpot Connecting MCP Server to clients, Before you begin; ThoughtSpot MCP integration; observed 2026-12-18]
- ThoughtSpot enforces each user's existing model and table permissions, including row-level and column-level security. Creating charts or dashboards also requires data-download and content-creation privileges. [ThoughtSpot Connecting MCP Server to clients, Before you begin; observed 2026-12-18]
- The MCP server exposes a `datasources` resource described as the list of ThoughtSpot data models the user can access. Its implementation returns each accessible model as a read-only MCP resource, and repository tests verify that listing resources returns datasource names and descriptions. Unlike the Spotter 3-specific `search_objects` tool, this resource is available across the guide's documented ThoughtSpot baseline, so listing available models is the required repeatable post-sign-in check. [MCP Server repository, `server.json` resources, `mcp-server.ts` `listResources`, and `mcp-server.spec.ts` List Resources tests; observed 2026-12-18]

## Credential flow

### Register the OAuth client {#register-oauth-client}

Use ThoughtSpot's public official registration form at `https://agent.thoughtspot.app/clients`:

- Give the client a recognizable **Client Name**.
- Enter the target **ThoughtSpot Instance URL** to associate this client with that instance and avoid asking every user to enter it during authorization. The field is optional; if it is left blank, each user must provide the instance URL during OAuth.
- Set **Redirect URIs** to `{{ gram.oauth.callback_url }}`.
- Keep **Token Endpoint Auth Method** at `client_secret_basic`, the form default and first method advertised by metadata.
- Leave **Scope (Optional)** blank because no official OAuth scope is documented for this server.
- Select both `authorization_code` and `refresh_token` under **Grant Types**.
- Select `code` under **Response Types**.
- Before selecting **Register Client**, be ready to copy the generated credentials: the next view shows the **OAuth Client ID** and **OAuth Client Secret** only once. Select **Register Client**, then copy both values immediately. If either value is lost before it is stored, return to the public form, register a new client, and use that new credential pair; the README directs unsupported-DCR clients to register a new client and confirms that prior generated details cannot be retrieved later.

[ThoughtSpot MCP OAuth Client Registration form; authorization-server metadata; MCP Server README, Manual client registration and Associate with a ThoughtSpot instance; observed 2026-12-18]

The authorization server is `https://agent.thoughtspot.app`. Its metadata publishes authorization endpoint `https://agent.thoughtspot.app/authorize`, token endpoint `https://agent.thoughtspot.app/token`, registration endpoint `https://agent.thoughtspot.app/register`, authorization-code and refresh-token grants, response type `code`, and plain/S256 PKCE. Speakeasy can discover this metadata directly when an administrator creates a custom authorization server with that issuer. [authorization-server metadata; observed 2026-12-18]

### Automatic-discovery limitation

Automatic discovery from the MCP endpoint remains unavailable:

- `POST https://agent.thoughtspot.app/mcp` returned `401` with a bearer challenge but no `resource_metadata` parameter.
- Both protected-resource metadata locations returned `404`.
- The paired catalogue discovery command therefore reported `auth: not discovered`, `DCR: unknown`, and `client_registration: none`.
- Authorization-server metadata independently advertises `/register`, so the failure does not mean that ThoughtSpot lacks DCR; the MCP endpoint simply does not link clients to the authorization server.

The catalogue therefore contains only the fixed `/mcp` remote and omits authentication-discovery fields. Automatic DCR cannot currently be selected from the catalogue flow, but the public registration form plus a custom authorization server and manual client provide a supported setup path. [live endpoint and metadata observations; GRW-597; observed 2026-12-18]

## Provider preparation

### Confirm the ThoughtSpot instance {#confirm-thoughtspot-instance}

Obtain the exact HTTPS URL of the ThoughtSpot application instance and confirm that it runs `10.11.0.cl` or later. If Spotter 3 capabilities are required, confirm `26.2.0.cl` or later. Each user must already be able to sign in and open the models and tables they need. Users who need to create charts or dashboards also need data-download and content-creation privileges. [ThoughtSpot Connecting MCP Server to clients, Before you begin; observed 2026-12-18]

## Speakeasy setup

### Guided setup {#guided-setup}

The paired ThoughtSpot wizard starts from **Add** in the catalogue. Adding the entry creates the ThoughtSpot server in a disabled state and routes the administrator to **Setup**. The wizard then:

1. Presents the setup plan.
2. Opens `https://agent.thoughtspot.app/clients` and supplies the Speakeasy API callback URL for **Redirect URIs**. It instructs the administrator to enter the intended **ThoughtSpot Instance URL** when they want to bind sign-in to that instance, keep `client_secret_basic`, leave scope blank, select `authorization_code` and `refresh_token`, select response type `code`, register the client, and copy the one-time **OAuth Client ID** and **OAuth Client Secret**.
3. Uses the shared credential flow to create or reuse the custom authorization server at `https://agent.thoughtspot.app`, commit the Manual per-user client, sign in, and test the connection before setup completes.

The wizard does not change ThoughtSpot's OAuth requirements or make automatic DCR available; it guides the supported manual registration and shared credential flow. [paired AICP wizard PR #922; ThoughtSpot registration form; authorization-server metadata; current AICP guided-setup and credential product-source behavior; observed 2026-12-18]

### Add the server in Speakeasy {#add-server-in-speakeasy}

For the manual fallback, use the ThoughtSpot catalogue entry only. Choose **User identity** because OAuth is delegated per person. The entry contains only `https://agent.thoughtspot.app/mcp`, and its authentication-discovery fields remain omitted because automatic discovery fails. [GRW-597 catalogue decision; paired AICP wizard PR #922; `doctrine/speakeasy-setup.md`; observed 2026-12-18]

### Connect your credentials {#connect-speakeasy-credentials}

From the ThoughtSpot server's **Settings > Sign-in > Credentials**, select **Add credential**, choose **Each person's own account** and **New from scratch**, then open **Choose an authorization server** and select **Create a custom authorization server**. On the authorization-server page, select **New Authorization Server**, enter issuer `https://agent.thoughtspot.app`, select **Discover**, and verify authorization endpoint `/authorize` and token endpoint `/token`. Selecting **Create** opens the new authorization server's detail page; select **Clients**, then **New Client**. Add a client for **Each user**, select client type **Manual**, enter the copied client ID and required secret, choose `client_secret_basic`, leave the scope override blank, and select **Create**. The client sheet closes on the **Clients** tab. Return to the ThoughtSpot server, select **Add credential**, choose **Each person's own account** and **New from existing**, then use **Copy from (required)** to choose the new client and select **Add credential** to submit. Enable the server and have each person sign in. [authorization-server metadata; current AICP authorization-server and credential product-source precedent; `doctrine/speakeasy-setup.md`; observed 2026-12-18]

### Verify the intended instance {#verify-intended-instance}

After either setup path signs the user in, list the available ThoughtSpot data models through the read-only `datasources` MCP resource and confirm that a known model from the intended instance appears. A missing expected model can indicate that OAuth used the wrong ThoughtSpot instance; confirm the instance URL, reconnect, and repeat the same list operation. This check does not create or change content and works on both the `10.11.0.cl` baseline and Spotter 3-capable instances. [MCP Server repository, `server.json` resources, `mcp-server.ts` `listResources`, and `mcp-server.spec.ts` List Resources tests; observed 2026-12-18]

## Setup-affecting constraints

- The hosted MCP URL is shared and fixed. Associating the ThoughtSpot instance during manual client registration prevents each user from having to enter it during OAuth; otherwise each user supplies it at sign-in. [ThoughtSpot registration form and README; observed 2026-12-18]
- The instance must run `10.11.0.cl` or later; Spotter 3 requires `26.2.0.cl` or later. [ThoughtSpot Connecting MCP Server to clients, Before you begin; observed 2026-12-18]
- Existing user permissions, RLS, and CLS remain in force. Chart or dashboard creation requires data-download and content-creation privileges. [ThoughtSpot Connecting MCP Server to clients, Before you begin; observed 2026-12-18]
- The client secret is required for the selected `client_secret_basic` method even where Speakeasy presents a generic optional-secret label. [authorization-server metadata; registration-form selection; observed 2026-12-18]
- No OAuth scope is officially documented, so both registration and Speakeasy scope fields remain blank. [official-source sweep; observed 2026-12-18]
- No commercial edition or plan is named by the official sources, so none is asserted. [official-source sweep; observed 2026-12-18]

## Research limitations

- Automatic DCR through the catalogue could not be completed because the MCP endpoint does not expose protected-resource metadata. The documented manual path avoids that discovery dependency.
- Browser authorization was not completed because it requires a human ThoughtSpot account and compatible application instance. Registration-form labels and behavior were verified publicly; the final consent controls are not claimed.
- The paired catalogue and guided setup are represented by GRW-597 and AICP PR #922 and are not copied from private catalogue content. The entry still includes only the fixed `/mcp` endpoint and omits authentication-discovery fields; the wizard guides manual registration rather than adding discovery.

## Operator decisions

- Prefer the paired guided setup from the ThoughtSpot catalogue; retain the manual **User identity** setup as a fallback for the same fixed `/mcp` endpoint.
- Use manual OAuth registration with `client_secret_basic`, grants `authorization_code` and `refresh_token`, response type `code`, the Speakeasy callback, and no scope.
- Associate the ThoughtSpot instance URL during registration to simplify each user's sign-in.
- Create and discover a custom ThoughtSpot authorization server in Speakeasy, store the one-time client credentials as a Manual client, and attach that existing client to the server.
- Preserve the automatic-discovery limitation; do not claim the catalogue can use DCR until protected-resource metadata is available.
- After sign-in, list the read-only `datasources` resource and confirm that a known model appears to catch an accidental connection to the wrong ThoughtSpot instance across all supported versions.

## Provenance

### Source inventory

1. ThoughtSpot Developers, [Connecting MCP Server to clients](https://developers.thoughtspot.com/docs/connect-mcp-server-to-clients), official, observed 2026-12-18. Establishes prerequisites, permissions, endpoints, OAuth registration paths, and instance selection.
2. ThoughtSpot Developers, [ThoughtSpot Spotter MCP Server](https://developers.thoughtspot.com/docs/mcp-integration), official, observed 2026-12-18. Establishes the MCP integration and compatible application baseline.
3. ThoughtSpot Developers, [MCP Server with Spotter 3 capabilities](https://developers.thoughtspot.com/docs/mcp-server-spotter3), official, observed 2026-12-18. Establishes Spotter 3 behavior; its minimum supported version is stated by the client-connection prerequisite page.
4. ThoughtSpot, [MCP Server repository](https://github.com/thoughtspot/mcp-server), especially [`server.json`](https://github.com/thoughtspot/mcp-server/blob/main/server.json), [`mcp-server.ts`](https://github.com/thoughtspot/mcp-server/blob/main/src/servers/mcp-server.ts), and [`mcp-server.spec.ts`](https://github.com/thoughtspot/mcp-server/blob/main/test/servers/mcp-server.spec.ts), official, observed 2026-12-18. Establishes the registry endpoint and transport, the version-independent read-only `datasources` resource and its tested listing behavior, manual registration, one-time credentials, and optional instance association.
5. ThoughtSpot, [MCP OAuth Client Registration](https://agent.thoughtspot.app/clients), official, observed 2026-12-18. Establishes current registration labels, supported choices, and the default token authentication method.
6. Live observations of `https://agent.thoughtspot.app/mcp`, both protected-resource metadata locations, and [authorization-server metadata](https://agent.thoughtspot.app/.well-known/oauth-authorization-server), official endpoint observations, observed 2026-12-18. Establishes the missing protected-resource metadata and the issuer, endpoints, methods, grants, response type, and PKCE methods.
7. `doctrine/speakeasy-setup.md` and current AICP guided-setup and authorization-server/client product-source precedent, observed 2026-12-18. Establishes the guided and manual catalogue paths, custom authorization-server discovery, Manual client, existing-client attachment, and availability controls.
8. GRW-597 and paired [AICP wizard PR #922](https://github.com/speakeasy-api/aicp/pull/922), observed 2026-12-18. Establish the paired catalogue and wizard scope: fixed `/mcp` endpoint, no auth-discovery fields, guided manual OAuth registration, shared credential flow, sign-in, and connection test.

### Source records

The structured source records are in `meta.yaml`. Section-level citations above bind every rendered setup fact to a public source, doctrine locator, current product-source precedent, or safe ticket reference and observation date.
