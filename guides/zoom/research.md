---
research_version: 1
slug: zoom
researched_at: "2026-12-17T23:52:24Z"
---

# Zoom — Research Dossier

Source ruling for this Guide: Zoom's MCP documentation and the Zoom-maintained
`zoom/skills` repository are the primary setup sources. Zoom's OAuth and General
App documentation establishes the Marketplace app flow. A live OAuth discovery
probe establishes the authorization server behavior for the catalogued remote.
All sources were observed on `2026-12-17`.

## Server facts

- **Remote URL:** `https://mcp.zoom.us/mcp/zoom/streamable`.
- **Transport:** Streamable HTTP.
- **Authentication:** Per-user OAuth through `https://zoom.us`. Each person
  authorizes the General App with their own Zoom account.
- **Client registration:** Manual. The protected-resource metadata points to
  `https://zoom.us`; its OAuth authorization-server metadata does not advertise
  Dynamic Client Registration or Client ID Metadata Documents. An administrator
  must create a user-managed General App in Zoom App Marketplace and provide its
  client ID and client secret to the Speakeasy AI Control Plane.
- **Current identity:** Zoom's maintained MCP guidance says the unified server is
  now registered upstream as `io.github.zoom/zoom-workspace`, while retaining the
  same endpoint. The Speakeasy catalog entry covered by this Guide is
  `com.zoom/mcp`, so that identifier is an alias in `meta.yaml`.
- **Access and feature gates:** Zoom notes that some accounts require Marketplace
  administrator pre-approval before users can authorize an app. Smart Recording
  and Meeting Summary are feature prerequisites for useful semantic meeting
  search, meeting assets, and transcript-rich recording content; they are not
  required merely to establish the OAuth connection.

## Credential flow

An administrator signs in to Zoom App Marketplace, opens **Developers > Created Apps**, selects the blue plus sign beside **Developer**, chooses **Build an app**, and creates a **General app** configured as **User-managed**. Under **Basic Info > OAuth Information**, the app uses `{{ gram.oauth.callback_url }}` for its environment's **OAuth redirect URL** and **OAuth allow lists** entry. Zoom issues separate development and production **Client ID** and **Client Secret** values; the administrator stores the pair for the environment being used and enters it in the Speakeasy AI Control Plane.

The app requests these nine granular scopes documented for the unified Zoom MCP
server:

- `meeting:read:search`
- `meeting:read:assets`
- `agentic_search:read:search`
- `cloud_recording:read:list_user_recordings`
- `cloud_recording:read:content`
- `docs:write:import`
- `docs:read:export`
- `hub:write:content`
- `hub:read:content`

The Speakeasy credential uses manual client registration against authorization
server `https://zoom.us`, the same client ID and secret, and the same nine
scopes. On first use, each person signs in to Zoom and approves access.

## Provider setup

### Create a General App {#create-general-app}

Zoom's current General App build flow uses this path:

1. Sign in to Zoom App Marketplace.
2. Select **Developers** in the lower-left corner to open **Created Apps**.
3. On **Created Apps**, select the blue plus sign next to **Developer**, then
   select **Build an app**.
4. Select **General app**, then **Create**.
5. On **Basic Info**, select the edit icon beside the generated app name, change the name, and, under **Select how the app is managed**, select **User-managed**.

The **Basic Info** page contains both **App Credentials** and **OAuth
Information**. Zoom generates separate development and production credentials.
Development credentials are appropriate while the app is being built and tested;
production credentials are for a published Marketplace app.

### Configure OAuth {#configure-oauth}

Under **Basic Info > OAuth Information**, set **OAuth redirect URL** to
`{{ gram.oauth.callback_url }}` and add the same complete URL under **OAuth
allow lists**. Zoom documents **Use Strict Mode URL** as an optional setting
that restricts redirects to exact matches; this Guide tells the administrator
to enable it because the Control Plane uses one fixed callback URL.

### Add Zoom MCP scopes {#add-zoom-mcp-scopes}

On **Scopes**, select **Add Scopes**. In the scope picker, locate the two `meeting:` scopes under the Meetings product, the `agentic_search:` scope under AI Companion, the two `cloud_recording:` scopes under Cloud Recording, the two `docs:` scopes under Docs, and the two `hub:` scopes under Hub. Check each required granular user scope and select **Done**. The required scopes are:

- `meeting:read:search`
- `meeting:read:assets`
- `agentic_search:read:search`
- `cloud_recording:read:list_user_recordings`
- `cloud_recording:read:content`
- `docs:write:import`
- `docs:read:export`
- `hub:write:content`
- `hub:read:content`

Enter a **Scope Description** explaining that the app uses the scopes to connect
its users to the unified Zoom MCP server. An unpublished beta app can be shared
only with members of the developer's Zoom account; serving users on other Zoom
accounts requires Zoom's publication flow. To test an unpublished app, add its
development credentials in the Speakeasy AI Control Plane, then start the Zoom
connection from the Control Plane. Do not start the test from Zoom's **Local
Test** page: that flow does not originate the OAuth state in the Control Plane,
so its callback is rejected.

### Copy the client credentials {#copy-client-credentials}

On **Basic Info > App Credentials**, copy the **Client ID** and **Client Secret**
for the app environment in use. Store both in an approved secret store. The
Guide must not ask users to expose the client secret anywhere except the Control
Plane credential form.

## Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use the fixed catalog path from `doctrine/speakeasy-setup.md`:

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, use **Search MCP servers...** to find **Zoom**.
5. Open **Zoom** and select **Add**.
6. In **Add to Project**, keep **User Identity** selected.
7. Select **Add to Project**. If the button instead reads **Continue**, select it,
   then select **Skip** on the guardrails step.

Because Zoom requires manual OAuth client registration, the server remains
**Disabled**. Select **Finish setup** to open **Settings > Sign-in**.

### Connect your credentials {#connect-speakeasy-credentials}

Under **Settings > Sign-in**, the **Add a credential** panel opens for the unfinished setup; if closed, select **Add credential** under **Credentials**.

1. Enter a recognizable **Name**.
2. Choose **Each person's own account**.
3. Under **Sign-in**, keep **New from scratch**.
4. Confirm the **Authorization Server** is `https://zoom.us`.
5. If **Client type** appears, choose **Manual**.
6. Enter the General App's **Client ID** and **Client secret**.
7. Under **Scopes**, select the same nine scopes configured on the app.
8. Select **Add credential**.

The Zoom redirect URI must exactly match `{{ gram.oauth.callback_url }}`. Then
open **Settings > General > Availability**, select **Enabled**, select **Save**,
and select **Continue** if prompted. Each person completes Zoom authorization
the first time they use the server.

## Setup sequence

1. Create a user-managed Zoom General App.
2. Configure the fixed callback and nine Zoom MCP scopes.
3. Copy the app credentials securely.
4. Add Zoom from the Speakeasy MCP Catalog with User Identity.
5. Add the manual per-user credential and enable the server.
6. Have each user complete Zoom authorization on first use.

## Caveats

- The redirect URI in Zoom must exactly match `{{ gram.oauth.callback_url }}`.
- Scope drift between the Zoom app and the Speakeasy credential can cause Zoom
  to reject authorization or cause individual MCP tools to report a missing
  scope.
- If the Zoom account requires app pre-approval, an account administrator must
  approve the app before users can authorize it.
- The Guide covers the unified Zoom Workspace endpoint in the catalogue. Zoom
  also documents separate product-specific MCP servers; those are different
  endpoints and are outside this Guide.

## Open questions

None.

## Provenance

- Zoom MCP Server, Zoom Developer Documentation:
  `https://developers.zoom.us/docs/mcp/zoom-mcp-server/` (observed
  `2026-12-17T23:52:24Z`). Establishes the hosted server, user OAuth model,
  endpoint, and MCP-specific scope requirements.
- Build your app, Zoom Developer Documentation:
  `https://developers.zoom.us/docs/build-flow/create-oauth-apps/` (observed
  `2026-12-17T23:52:24Z`). Establishes the current General App navigation,
  Basic Info, OAuth Information, App Credentials, Scopes, and Local Test labels.
- OAuth, Zoom Developer Documentation:
  `https://developers.zoom.us/docs/integrations/oauth/` (observed
  `2026-12-17T23:52:24Z`). Establishes Zoom's user OAuth authorization flow.
- OAuth information manifest schema, Zoom Developer Documentation:
  `https://developers.zoom.us/docs/build-flow/manifests/schema/oauth-information/`
  (observed `2026-12-17T23:52:24Z`). Establishes redirect URI, allow-list,
  user-operation, scope, and PKCE configuration fields for a General App.
- Zoom-maintained MCP guidance and default General App template:
  `https://github.com/zoom/skills/tree/main/skills/zoom-mcp` and
  `https://github.com/zoom/skills/blob/main/skills/rest-api/assets/marketplace-apps/marketplace-manifest-template-for-mcp-default.json`
  (observed `2026-12-17T23:52:24Z`). Establishes the current endpoint identity,
  Marketplace console path, nine-scope set, and user-managed General App model.
- Live endpoint and OAuth metadata observation (observed
  `2026-12-17T23:52:24Z`): an unauthenticated initialize request returned HTTP
  401 with protected-resource metadata at
  `https://zoom.us/.well-known/oauth-protected-resource/mcp/zoom/streamable`.
  Authorization-server metadata at
  `https://zoom.us/.well-known/oauth-authorization-server` identifies issuer
  `https://zoom.us`, authorization endpoint `https://zoom.us/oauth/authorize`,
  token endpoint `https://zoom.us/oauth/token`, and PKCE method `S256`; it does
  not advertise DCR or CIMD.
- Speakeasy setup doctrine: `doctrine/speakeasy-setup.md` (observed
  `2026-12-17T23:52:24Z`). Establishes the catalog, user identity, credential,
  and availability steps.
