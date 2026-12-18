---
research_version: 1
slug: snowflake
researched_at: 2026-12-18T03:37:28Z
---

# Snowflake — Research Dossier

## Server facts

- **Scope:** a Snowflake-managed MCP server that exposes one existing Cortex
  Agent through one configured `CORTEX_AGENT_RUN` tool. Snowflake also exposes
  the generated `ASYNC_AGENT_RUN_STATUS`, `AGENT_RUN_RESULT`, and
  `ASYNC_AGENT_RUN_CANCEL` tools for agent runs. Direct SQL execution, Cortex
  Search, Cortex Analyst, and generic UDF/stored-procedure MCP tools are
  outside this Guide, as is creation or design of the Cortex Agent itself. An
  existing Agent can still invoke those services.
- **Remote URL:**
  `https://<account_url>/api/v2/databases/<mcp_database>/schemas/<mcp_schema>/mcp-servers/<mcp_server_name>`.
  Snowflake constructs this account-specific endpoint from the account host
  and MCP server object names. It is a tenanted MCP Server URL: copy the
  account-specific URL produced by External setup into the Speakeasy AI
  Control Plane's **Hosted remotely** form.
- **Transport:** remote HTTP (`streamable-http`). Snowflake documents MCP
  JSON-RPC over HTTP `POST`. Since 2026-08-20, `tools/call` responses are a
  Server-Sent Events stream ending with `data: [DONE]`, and clients must send
  `Accept: application/json, text/event-stream` (re-verified on
  `cortex-agents-mcp`, 2026-09-30). The Speakeasy AI Control Plane proxies
  remote servers over streamable-http, so no guide step changes.
- **Authentication:** OAuth 2.0 using a manually registered, confidential
  custom Snowflake OAuth security integration. Snowflake recommends OAuth over
  hardcoded Programmatic Access Tokens and does not support Dynamic Client
  Registration for its managed MCP server.
- **Credentials:** `SYSTEM$SHOW_OAUTH_CLIENT_SECRETS` returns one JSON
  object string with uppercase keys, in this order:
  `{"OAUTH_CLIENT_SECRET_2":"…","OAUTH_CLIENT_SECRET":"…","OAUTH_CLIENT_ID":"…"}`
  (Snowflake Knowledge Base sample output). `OAUTH_CLIENT_SECRET_2` is the
  secondary secret used for rotation. This Guide uses `OAUTH_CLIENT_ID` and
  `OAUTH_CLIENT_SECRET`. The function reference's output table lists the
  same names in lowercase, but Snowflake JSON element names are
  case-sensitive, so a lowercase path such as `:oauth_client_id` does not
  match the returned key and yields `NULL`. Extraction paths must use the
  uppercase keys.
- **Existing-agent requirement:** the application owner must supply an
  existing Cortex Agent's database, schema, and agent name. Before creating the
  MCP server, combine them as
  `<cortex_agent_fqn> = <agent_database>.<agent_schema>.<agent_name>`.
  `CORTEX_AGENT_RUN` requires this fully qualified identifier.
- **Session access:** each user authenticates separately. The OAuth session
  uses the user's `DEFAULT_ROLE`. Snowflake can include secondary roles in an
  agent session, but this Guide disables them with
  `OAUTH_USE_SECONDARY_ROLES = NONE` so the runtime role defines the session's
  access. Each user needs a non-null `DEFAULT_WAREHOUSE`. The default role
  needs `USAGE` on the MCP server, the Cortex Agent and their parent
  namespaces, `USAGE` on the default warehouse, and the privileges required
  by every object the existing agent invokes.
- **Cortex access gate:** the runtime role needs the
  `SNOWFLAKE.CORTEX_AGENT_USER` database role (or the broader
  `SNOWFLAKE.CORTEX_USER` database role). This Guide grants the narrower role.
  If the Agent uses Cortex Analyst tools, the runtime role also needs
  `SNOWFLAKE.CORTEX_ANALYST_USER`; `CORTEX_AGENT_USER` does not include Cortex
  Analyst access.
- **Role separation:** use `ACCOUNTADMIN` only for the OAuth integration, or
  use an organization-approved delegated role with global
  `CREATE INTEGRATION`. Use non-privileged roles for MCP creation and runtime.
  Snowflake blocks `ACCOUNTADMIN`, `SECURITYADMIN`, `GLOBALORGADMIN`, and
  `ORGADMIN` from custom Snowflake OAuth by default; adding one to
  `ALLOWED_ROLES_LIST` does not override that block.
- **Creation/access privileges:** the MCP-server creator needs `CREATE MCP
  SERVER` on the target schema, namespace access, and `USAGE` on the Cortex
  Agent referenced by the server specification. The connecting runtime role
  needs `USAGE` on both the MCP server and Cortex Agent. Access to the MCP
  server alone does not grant access to its tool.
- **Target namespace requirement:** before requesting namespace grants or
  running `CREATE MCP SERVER`, the application owner must provide an existing,
  approved MCP database and schema. If either object does not exist, have the
  Snowflake object/security owner create it through the organization's approved
  process before continuing. Snowflake's managed-MCP documentation says to
  navigate to the desired database and schema but does not prescribe a
  dedicated creation UI for this flow.
- **Agent-tool privileges:** because the agent runs with the connecting user's
  default role, the application/agent owner must also grant that role every
  privilege required by the agent's configured tools. Snowflake specifically
  calls out namespace and object access for Cortex Search services, semantic
  views and their data, functions or procedures, and referenced agents. The
  exact set is agent-specific and must come from the agent owner.
- **Availability:** Snowflake-managed MCP servers and Cortex Agents are not
  available in the People's Republic of China; managed MCP servers are also
  unsupported in government regions.
- **PrivateLink:** SaaS clients use the public MCP URL. PrivateLink accounts
  add `USE_PRIVATELINK_FOR_AUTHORIZATION_ENDPOINT = TRUE` to the OAuth
  integration so browser authorization uses PrivateLink while the token
  endpoint remains publicly reachable.

## Credential flow

Who acts: a Snowflake role/security administrator creates and assigns the
runtime role. The Cortex Agent owner supplies the existing agent's three-part
name and the complete privileges its configured tools require. A role
delegated `CREATE MCP SERVER` creates the server. `ACCOUNTADMIN`, or a
delegated integration-owner role with global `CREATE INTEGRATION`, creates the
OAuth security integration.

What gets created:

1. A non-privileged `<mcp_access_role>` assigned to each connecting user.
2. A Snowflake-managed MCP server with one Cortex Agent tool.
3. A confidential custom OAuth security integration restricted to
   `<mcp_access_role>`.

Keep the role that creates the OAuth security integration selected through
credential retrieval because that role owns the integration. Switch away only
after `SYSTEM$SHOW_OAUTH_CLIENT_SECRETS` succeeds.

| Speakeasy value | Snowflake origin |
| --- | --- |
| Client ID | `OAUTH_CLIENT_ID` returned at {#copy-oauth-credentials} |
| Client Secret | `OAUTH_CLIENT_SECRET` returned at {#copy-oauth-credentials} |
| Not used | `OAUTH_CLIENT_SECRET_2` (secondary rotation secret) |

Enter `{{ gram.oauth.callback_url }}` directly as `OAUTH_REDIRECT_URI` at
{#create-oauth-integration}. Snowflake does not support Dynamic Client
Registration, so the manually registered client ID and secret are required.

## Console walkthrough

### Open a Snowflake SQL workspace {#open-snowflake-workspace}

- Sign in at `https://app.snowflake.com`.
- Select **Projects** > **Workspaces**.
- Select **+** beside a folder (or **+ Add New** on first use), then select
  **SQL File**. This opens a blank SQL file as an editor tab.
- Use the workspace context controls to select an available warehouse and the
  organization-approved role for each statement group below. Snowflake's
  public Workspaces documentation does not publish a stable label or path for
  the role selector. Do not leave `ACCOUNTADMIN` selected after creating the
  OAuth integration.
- For every SQL statement below, replace each complete angle-bracket
  placeholder, including the `<` and `>` characters, with the corresponding
  owner-supplied value. Paste the completed statement into the SQL file,
  select the complete statement, and invoke **Run selected** with
  `Ctrl+Enter` on Windows/Linux or `Command+Return` on macOS. For a block that
  contains multiple statements, select and run each completed statement
  separately.
- Screenshot note: **Projects** > **Workspaces**, the **+** menu with
  **SQL File**, and the role/warehouse context controls.

### Create and assign the MCP access role {#grant-first-connection-access}

- Obtain the approved non-privileged role name, connecting usernames, default
  warehouse, existing Cortex Agent database/schema/name, and the complete
  agent-tool grants from the security and agent owners.
- With `USERADMIN` or a delegated role holding account-level `CREATE ROLE`,
  create the runtime role:

  ```sql
  CREATE ROLE IF NOT EXISTS <mcp_access_role>;
  ```

- With `ACCOUNTADMIN` or the role authorized to grant Snowflake database
  roles, grant the Cortex Agents-only database role:

  ```sql
  GRANT DATABASE ROLE SNOWFLAKE.CORTEX_AGENT_USER
    TO ROLE <mcp_access_role>;
  ```

- If the existing Agent uses Cortex Analyst tools, use the same database-role
  grant authority to run:

  ```sql
  GRANT DATABASE ROLE SNOWFLAKE.CORTEX_ANALYST_USER
    TO ROLE <mcp_access_role>;
  ```

- With the role that owns `<mcp_access_role>` or holds `MANAGE GRANTS`, assign
  it to every connecting user:

  ```sql
  GRANT ROLE <mcp_access_role> TO USER <username>;
  ```

- With the security/agent owner role, grant warehouse and existing-agent
  access:

  ```sql
  GRANT USAGE ON WAREHOUSE <warehouse_name>
    TO ROLE <mcp_access_role>;

  GRANT USAGE ON DATABASE <agent_database>
    TO ROLE <mcp_access_role>;

  GRANT USAGE ON SCHEMA <agent_database>.<agent_schema>
    TO ROLE <mcp_access_role>;

  GRANT USAGE ON AGENT <agent_database>.<agent_schema>.<agent_name>
    TO ROLE <mcp_access_role>;
  ```

- Have the agent owner grant `<mcp_access_role>` every additional privilege
  required by the objects configured in that agent. Do not infer these grants
  from MCP server access; Snowflake evaluates the agent using the connecting
  user's default role.
- With the role authorized to alter each user, set the defaults:

  ```sql
  ALTER USER <username>
    SET DEFAULT_ROLE = '<mcp_access_role>'
        DEFAULT_WAREHOUSE = '<warehouse_name>';
  ```

- Screenshot note: successful role, database-role, object-grant, and
  user-change results, with identities redacted where policy requires.

### Create the Cortex Agent MCP server {#create-cortex-agent-mcp-server}

- Obtain the approved MCP server database, schema, name, MCP tool name, title,
  and description from the application owner. Confirm the target MCP database
  and schema already exist before requesting grants or running the creation
  SQL. If either is absent, have the Snowflake object/security owner create it
  through the organization's approved process, then retain the resulting
  database and schema names. Snowflake's public managed-MCP page does not name
  a dedicated UI path for creating these namespace objects.
- Obtain the approved
  `<mcp_server_creator_role>` name from the security owner and confirm that
  role is assigned to the Snowflake user who will create the MCP server.
- Have the security owner grant the server-creator role access to the MCP
  namespace and the existing Cortex Agent:

  ```sql
  GRANT USAGE ON DATABASE <mcp_database>
    TO ROLE <mcp_server_creator_role>;

  GRANT USAGE ON SCHEMA <mcp_database>.<mcp_schema>
    TO ROLE <mcp_server_creator_role>;

  GRANT CREATE MCP SERVER ON SCHEMA <mcp_database>.<mcp_schema>
    TO ROLE <mcp_server_creator_role>;

  GRANT USAGE ON DATABASE <agent_database>
    TO ROLE <mcp_server_creator_role>;

  GRANT USAGE ON SCHEMA <agent_database>.<agent_schema>
    TO ROLE <mcp_server_creator_role>;

  GRANT USAGE ON AGENT <agent_database>.<agent_schema>.<agent_name>
    TO ROLE <mcp_server_creator_role>;
  ```

- Before running `CREATE MCP SERVER`, form and record the fully qualified
  Cortex Agent identifier exactly as:
  `<cortex_agent_fqn> = <agent_database>.<agent_schema>.<agent_name>`.
- Switch to `<mcp_server_creator_role>` and create the server:

  ```sql
  CREATE MCP SERVER <mcp_database>.<mcp_schema>.<mcp_server_name>
    FROM SPECIFICATION $$
      tools:
        - title: "<approved_title>"
          name: "<mcp_tool_name>"
          type: "CORTEX_AGENT_RUN"
          identifier: "<cortex_agent_fqn>"
          description: "<approved_description>"
    $$;
  ```

- Retain the exact MCP database, schema, and server name. Snowflake's endpoint
  shape is
  `https://<account_url>/api/v2/databases/<mcp_database>/schemas/<mcp_schema>/mcp-servers/<mcp_server_name>`.
- Before obtaining the account URL, ask the account or network security owner
  whether the Snowflake account uses PrivateLink. If it does, have that owner
  confirm that the **Account/Server URL** you will copy is the public hostname,
  not the PrivateLink hostname.
- To obtain the account URL in Snowsight, select your user name, select
  **Connect a tool to Snowflake**, and locate the **Account Details** dialog.
  Copy **Account/Server URL**. For `<account_url>`, use the confirmed public
  Account/Server hostname without the leading `https://` or a trailing `/`;
  the MCP endpoint template already supplies the scheme.
  `USE_PRIVATELINK_FOR_AUTHORIZATION_ENDPOINT = TRUE` affects the browser
  authorization endpoint, not the public MCP Server URL.
- Form the account-specific MCP Server URL from that hostname and the retained
  MCP database, schema, and server name, then retain it for
  {#add-server-in-speakeasy}.
- Screenshot note: the approved `CORTEX_AGENT_RUN` specification and
  successful result. The Cortex Agent's three-part identifier should be
  visible; redact organization-sensitive names if policy requires.

### Grant access to the MCP server {#grant-mcp-server-access}

- With the security owner role, grant the runtime role namespace access and
  `USAGE` on the MCP server created at
  {#create-cortex-agent-mcp-server}:

  ```sql
  GRANT USAGE ON DATABASE <mcp_database>
    TO ROLE <mcp_access_role>;

  GRANT USAGE ON SCHEMA <mcp_database>.<mcp_schema>
    TO ROLE <mcp_access_role>;

  GRANT USAGE ON MCP SERVER <mcp_database>.<mcp_schema>.<mcp_server_name>
    TO ROLE <mcp_access_role>;
  ```

- Recovery: if authorization succeeds but initialization fails, confirm the
  user's `DEFAULT_ROLE`, `DEFAULT_WAREHOUSE`, role assignment, and warehouse
  `USAGE`. If the MCP server is visible but the Agent tool cannot run, confirm
  `SNOWFLAKE.CORTEX_AGENT_USER`, Cortex Agent `USAGE`, parent namespace
  `USAGE`, and every privilege required by the agent's configured tools.
- Screenshot note: successful MCP namespace and server grants.

### Create the OAuth integration {#create-oauth-integration}

- Before the command, confirm that the connecting users' `DEFAULT_ROLE` is the
  non-privileged `<mcp_access_role>`. `ACCOUNTADMIN`, `SECURITYADMIN`,
  `GLOBALORGADMIN`, and `ORGADMIN` are setup/admin roles and are blocked from
  custom Snowflake OAuth by default, even when listed in
  `ALLOWED_ROLES_LIST`.
- Obtain the approved integration name and ask the account/network security
  owner whether this Snowflake account uses PrivateLink.
- Switch to `ACCOUNTADMIN`, or an organization-approved delegated role with
  global `CREATE INTEGRATION`, and run:

  ```sql
  CREATE SECURITY INTEGRATION <integration_name>
    TYPE = OAUTH
    OAUTH_CLIENT = CUSTOM
    ENABLED = TRUE
    OAUTH_CLIENT_TYPE = 'CONFIDENTIAL'
    OAUTH_REDIRECT_URI = '{{ gram.oauth.callback_url }}'
    OAUTH_USE_SECONDARY_ROLES = NONE
    ALLOWED_ROLES_LIST = ('<mcp_access_role>');
  ```

- For a PrivateLink account, add
  `USE_PRIVATELINK_FOR_AUTHORIZATION_ENDPOINT = TRUE`.
- An unquoted integration name is stored uppercase. Keep the exact
  integration-owner role selected for {#copy-oauth-credentials}.
- Screenshot note: the statement and successful result; no credential appears.

### Copy the OAuth credentials {#copy-oauth-credentials}

- Still using the role that created and owns the integration, run:

  ```sql
  WITH oauth_secrets AS (
    SELECT PARSE_JSON(
      SYSTEM$SHOW_OAUTH_CLIENT_SECRETS('<INTEGRATION_NAME>')
    ) AS secret_values
  )
  SELECT
    secret_values:"OAUTH_CLIENT_ID"::STRING AS "OAUTH_CLIENT_ID",
    secret_values:"OAUTH_CLIENT_SECRET"::STRING AS "OAUTH_CLIENT_SECRET"
  FROM oauth_secrets;
  ```

- Use the uppercase, case-sensitive integration name in single quotes.
- The query parses the returned JSON object and projects the two required
  values into separate named result columns without surrounding JSON quotes.
  The paths use the uppercase keys exactly as returned; element names are
  case-sensitive.
- Copy the result cell under `OAUTH_CLIENT_ID` as **Client ID**.
- Copy the result cell under `OAUTH_CLIENT_SECRET` as **Client Secret**.
- Recovery: if either cell shows `NULL`, the path casing does not match the
  returned key; rerun the query with the uppercase keys exactly as shown.
- Representative sanitized raw output of
  `SELECT SYSTEM$SHOW_OAUTH_CLIENT_SECRETS('<INTEGRATION_NAME>');`, one
  string in one result cell, key order as in Snowflake's sample:

  ```json
  {"OAUTH_CLIENT_SECRET_2":"REDACTED_SECONDARY_SECRET","OAUTH_CLIENT_SECRET":"REDACTED_CLIENT_SECRET","OAUTH_CLIENT_ID":"REDACTED_CLIENT_ID"}
  ```

- Field mapping: `OAUTH_CLIENT_ID` → **Client ID**; `OAUTH_CLIENT_SECRET` →
  **Client Secret**; `OAUTH_CLIENT_SECRET_2` → not used. The query omits
  `OAUTH_CLIENT_SECRET_2`; do not use that secondary secret for initial
  setup.
- Store both selected values in the approved password manager, then switch
  away from the integration-owner role.
- Screenshot exception: the result exposes secrets and must not be captured.

## Speakeasy setup

Per-guide values rendered into the canonical `doctrine/speakeasy-setup.md`
skeleton (doctrine pinned to gram `main` `68b3f78`, observed 2026-09-30):

- Provider: Snowflake.
- Remote URL: the account-specific URL template in Server facts and
  `meta.yaml`; External setup forms it at {#create-cortex-agent-mcp-server}.
- Add-server path: **Custom remote path** only (**Hosted remotely**) because
  the URL is account-specific (`remotes[].tenanted: true`). Do not render a
  catalog path or a presence question.
- Authentication Option: manually registered confidential Snowflake OAuth
  security integration → **User Identity**.
- Probe outcome: not probed live. No account is available, and unknown
  account hosts return `404` HTML for the MCP path and every well-known path
  (observed 2026-09-30 against placeholder hosts). Snowflake documents that a
  connecting client receives `401` with a `WWW-Authenticate` header pointing
  to Protected Resource Metadata, so the create form likely preselects
  **User Identity**; the Writer says to select it if it is not already.
- PRM: documented, not observed. By default (no External OAuth binding and no
  `OAUTH_SCOPES_SUPPORTED`), MCP servers use Snowflake OAuth and advertise
  `session:role:all` as the only supported scope. The PRM's
  `authorization_servers` value and whether the account publishes RFC 8414 /
  OpenID metadata are not documented.
- CIMD/DCR: Snowflake states the managed MCP server does not support dynamic
  client registration. CIMD is not documented. Automatic registration at
  creation therefore fails and the server is kept **Disabled** (expected).
- Registration choice: **Manual** with the integration's client ID and
  secret. Lead with the picker's discovered provider; when no Snowflake
  provider is offered (discovery unavailable), render the custom identity
  provider route with **Issuer URL** `https://<account_url>`,
  **Authorization Endpoint** `https://<account_url>/oauth/authorize`, and
  **Token Endpoint** `https://<account_url>/oauth/token-request`
  (`oauth-custom`, re-verified 2026-09-30). The issuer value is the account
  URL by inference, not documentation.
- Scope string for **Advanced > Scope**: `session:role:all`. Snowflake
  documents that clients requesting it get a session in the user's
  `DEFAULT_ROLE`, which this guide sets to `<mcp_access_role>`. Blank would
  request every PRM scope, which grows if an administrator sets
  `OAUTH_SCOPES_SUPPORTED`, so the Writer says not to leave it blank. In the
  custom-provider route, **Scope (override)** takes the same single value.
- **Client ID** and **Client secret**: `OAUTH_CLIENT_ID` and
  `OAUTH_CLIENT_SECRET` from {#copy-oauth-credentials}. The integration is
  `CONFIDENTIAL`, so the secret is required despite the "Optional"
  placeholder.
- Redirect URI: `{{ gram.oauth.callback_url }}` registered as
  `OAUTH_REDIRECT_URI` at {#create-oauth-integration}. The remote Identity
  section does not display it; the custom-provider **Add Client** form does.
- Further reading:
  `https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp`.

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select
**MCP**, then click **Add new** to open **Add MCP server**. Choose **Hosted
remotely**. On **New remote MCP server**, paste the account-specific URL
retained at {#create-cortex-agent-mcp-server} into **MCP server URL**, leave
**User session issuer** at its default, and click **Verify connectivity**.
Under **Identity**, select **User Identity** if it is not preselected, then
click **Save**. Automatic registration fails, so the server is kept
**Disabled** and the result says to finish setup in **Settings > Identity**;
this is expected.

Screenshot note: **New remote MCP server** after **Verify connectivity**,
with **User Identity** selected.

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find **Identity**. Confirm **User
Identity**. Under **Choose an identity provider**, confirm the preselected
provider is on the Snowflake account hostname (**Will be created** is
expected). Choose **Manual**, paste the values from {#copy-oauth-credentials}
into **Client ID** and **Client secret**, enter `session:role:all` under
**Advanced > Scope**, and click **Save** (**Save changes** if asked). When no
Snowflake provider is offered, use **Create a custom identity provider** >
**New Remote Identity Provider** with the issuer and endpoints above, then
**Add Client** (**Client Type** **Manual**, **Client ID**, **Client Secret
(optional)**, **Scope (override)** `session:role:all`, confirm **Redirect
URI**), and select it on the server as **Existing client**. Finish with
**Settings > Danger Zone > Server Availability**: turn on **Enable MCP
server** so it shows **Enabled**.

Screenshot note: **Settings > Identity** with **User Identity**, the
Snowflake provider, **Manual**, and **Advanced > Scope** filled; values
redacted.

When a client first requests Snowflake access, Snowflake's OAuth flow opens in
a browser. The user signs in with their own Snowflake credentials and consents
to the non-privileged default role. The resulting session uses that user's
`DEFAULT_ROLE`.

This guide covers setup only. For anything beyond it — billing, tool behavior,
limits — see [Snowflake's MCP documentation](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp).

## Open questions

- Snowflake's public Workspaces documentation shows role and warehouse context
  controls but does not publish a stable label or navigation path for the role
  selector. The walkthrough therefore refers conceptually to the workspace
  role context control rather than inventing a UI label.
- No Snowflake account was available to probe the MCP URL. Unconfirmed: the
  PRM's `authorization_servers` value, whether the account publishes
  authorization-server metadata the dashboard can discover (which decides
  whether the picker offers a Snowflake provider or the custom route is
  needed), and that the issuer is `https://<account_url>`. Verify against a
  live account before removing the custom-provider fallback.

## Provenance

### Source inventory

- **Product/admin, SQL, and developer docs — `docs.snowflake.com`:** primary
  managed MCP, Cortex Agent access, OAuth, SQL, grants, account URL, and
  current Workspaces facts.
- **Developer quickstarts — `quickstarts.snowflake.com`:** reviewed the
  managed MCP quickstart. It uses a PAT and a broader demonstration, so the
  current product docs and OAuth assignment take precedence.
- **Support/community — `community.snowflake.com`:** a Knowledge Base
  article supplies the only first-party sample of
  `SYSTEM$SHOW_OAUTH_CLIENT_SECRETS` output, which fixes the returned key
  casing. No other article added first-connection facts.
- **Indexes:** `https://docs.snowflake.com/llms.txt` and
  `https://docs.snowflake.com/en/user-guide/snowflake-cortex/llms.txt`.

The 15 sources requested by GRW-626 were re-observed at
`2026-12-18T03:37:28Z`. The official pages and indexes remained reachable. The
changes to Cortex Analyst access, secondary-role behavior, and generated Agent
run-management tools are reflected above.

- `https://docs.snowflake.com/llms.txt` — documentation-property inventory and
  account URL guidance.
- `https://docs.snowflake.com/en/user-guide/snowflake-cortex/llms.txt` —
  Cortex documentation inventory.
- `https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp`
  — managed MCP overview; URL, transport, OAuth, role/default-warehouse
  behavior, `CORTEX_AGENT_RUN`, access control, PrivateLink, availability, and
  limitations.
- `https://docs.snowflake.com/en/sql-reference/sql/create-mcp-server` —
  `CORTEX_AGENT_RUN` specification and creator/tool privilege requirements.
- `https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-setup`
  — `SNOWFLAKE.CORTEX_AGENT_USER`, default-role behavior, Agent and namespace
  grants, and privileges required by agent tools.
- `https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-manage`
  — existing Agent UI location and agent-object context.
- `https://docs.snowflake.com/en/user-guide/oauth-custom`,
  `https://docs.snowflake.com/en/user-guide/oauth-snowflake-overview`, and
  `https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-oauth-snowflake`
  — confidential custom OAuth, `ALLOWED_ROLES_LIST`, secondary-role behavior,
  integration privileges, and privileged-role blocks.
- `https://docs.snowflake.com/en/sql-reference/functions/system_show_oauth_client_secrets`
  — returned credential elements and uppercase integration-name requirement.
  Its output table lists element names in lowercase and gives no sample
  output; re-observed at `2026-10-23T00:56:08Z`.
- `https://community.snowflake.com/s/article/How-To-Generate-renewed-access-token-using-Refresh-Token-in-OAuth2`
  — Snowflake Knowledge Base sample output of
  `SYSTEM$SHOW_OAUTH_CLIENT_SECRETS`, showing the uppercase keys
  `OAUTH_CLIENT_SECRET_2`, `OAUTH_CLIENT_SECRET`, and `OAUTH_CLIENT_ID`, in
  that order; observed at `2026-10-23T00:56:08Z`.
- `https://docs.snowflake.com/en/user-guide/querying-semistructured` —
  parsing JSON text into a `VARIANT`, extracting first-level JSON values into
  separate columns, casting string values to remove surrounding quotes, and
  case-sensitive element names in path and bracket notation; re-observed at
  `2026-10-23T00:56:08Z`.
- `https://docs.snowflake.com/en/sql-reference/sql/create-role`,
  `https://docs.snowflake.com/en/sql-reference/sql/grant-role`,
  `https://docs.snowflake.com/en/sql-reference/sql/grant-database-role`, and
  `https://docs.snowflake.com/en/sql-reference/sql/grant-privilege` — runtime
  role creation, assignment, database-role grant, and object grants.
- `https://docs.snowflake.com/en/user-guide/ui-snowsight/workspaces` and
  `https://docs.snowflake.com/en/user-guide/ui-snowsight/workspaces-working`
  — current SQL editor navigation, blank SQL-file behavior, and the
  **Run selected** execution control and keyboard shortcuts.
- `https://docs.snowflake.com/en/user-guide/admin-account-identifier` and
  `https://docs.snowflake.com/en/user-guide/gen-conn-config` — browser path to
  **Account Details**, the **Account/Server URL** field, and preferred
  hostname formatting.
- `https://quickstarts.snowflake.com/guide/getting-started-with-snowflake-mcp-server/index.html`
  — official managed MCP creation and endpoint example; PAT path not used.
- `doctrine/speakeasy-setup.md` (gram `main` `68b3f78`, observed
  2026-09-30) — canonical Speakeasy labels, Identity section, Manual and
  custom-provider routes, Server Availability, and fixed anchors.
- Re-observed 2026-09-30: `cortex-agents-mcp` (SSE `tools/call` since
  2026-08-20, `Accept` header, no DCR, default PRM scope `session:role:all`,
  `WWW-Authenticate` 401 behavior) and `oauth-custom` (authorize and
  token-request endpoints, scope values).
