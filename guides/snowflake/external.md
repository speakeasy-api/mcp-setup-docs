---
setup_version: 1
---

# Snowflake setup

You’ll need:

- An existing Cortex Agent and its database, schema, and name.
- A Snowflake warehouse and the usernames of the people who will connect.
- `USERADMIN`, or a delegated role with account-level `CREATE ROLE`, to create the MCP access role.
- `ACCOUNTADMIN`, or a role authorized to grant Snowflake database roles, to grant `SNOWFLAKE.CORTEX_AGENT_USER` to the MCP access role and, if the Agent uses Cortex Analyst tools, to grant `SNOWFLAKE.CORTEX_ANALYST_USER`.
- A role with `CREATE MCP SERVER` on the target schema, namespace access, and `USAGE` on the existing Cortex Agent to create the MCP server.
- `ACCOUNTADMIN`, or a delegated role with the global `CREATE INTEGRATION` privilege, to create the OAuth integration.
- A role authorized to alter each connecting user and set their `DEFAULT_ROLE` to the non-privileged MCP access role. Snowflake blocks `ACCOUNTADMIN`, `SECURITYADMIN`, `GLOBALORGADMIN`, and `ORGADMIN` from custom Snowflake OAuth by default.
- If you do not hold all these roles or privileges, teammates who do can complete the corresponding steps.

This setup is not supported in China or government regions.

## Choose a setup method

- [**Guided setup (recommended)**](speakeasy.md#guided-setup) walks you through configuration in Speakeasy and shows you what to configure in Snowflake.
- **Manual setup**. Start with [Snowflake SQL configuration](#open-snowflake-workspace), then [add the server and configure its identity](speakeasy.md#add-server-in-speakeasy).

### Open a Snowflake SQL workspace {#open-snowflake-workspace}

1. Select **Projects** > **Workspaces**.
2. Select **+** beside a folder, or select **+ Add New** on first use.
3. Select **SQL File**.
4. In the workspace context controls, select the organization-approved role for the statement group you are running.
5. Select an available warehouse.
6. Before pasting any SQL from this guide, replace every complete angle-bracket placeholder, including the `<` and `>` characters, with the corresponding value supplied by the named owner.
7. Paste each completed statement into the blank SQL file.
8. Select the complete statement.
9. Invoke **Run selected** with `Ctrl+Enter` on Windows/Linux or `Command+Return` on macOS.

When a code block contains multiple statements, select and run each completed statement separately.

<!-- screenshot: Projects > Workspaces, the + menu with SQL File, and the role/warehouse context controls -->

### Create and assign the MCP access role {#grant-first-connection-access}

1. Obtain the approved non-privileged role name, connecting usernames, default warehouse, existing Cortex Agent database, schema, and name, and complete agent-tool grants from the security and agent owners. Ask the agent owner whether the Agent uses Cortex Analyst tools.
2. With `USERADMIN` or a delegated role holding account-level `CREATE ROLE`, run:

   ```sql
   CREATE ROLE IF NOT EXISTS <mcp_access_role>;
   ```

3. With `ACCOUNTADMIN` or the role authorized to grant Snowflake database roles, run:

   ```sql
   GRANT DATABASE ROLE SNOWFLAKE.CORTEX_AGENT_USER
     TO ROLE <mcp_access_role>;
   ```

4. If the existing Agent uses Cortex Analyst tools, use the same database-role grant authority to run:

   ```sql
   GRANT DATABASE ROLE SNOWFLAKE.CORTEX_ANALYST_USER
     TO ROLE <mcp_access_role>;
   ```

5. With the role that owns `<mcp_access_role>` or holds `MANAGE GRANTS`, run this statement for each connecting user:

   ```sql
   GRANT ROLE <mcp_access_role> TO USER <username>;
   ```

6. With the security or agent owner role, run:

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

7. Have the agent owner grant `<mcp_access_role>` every additional privilege required by the objects configured in the existing Cortex Agent.
8. With the role authorized to alter each user, run:

   ```sql
   ALTER USER <username>
     SET DEFAULT_ROLE = '<mcp_access_role>'
         DEFAULT_WAREHOUSE = '<warehouse_name>';
   ```

<!-- screenshot: successful role, database-role, object-grant, and user-change results, with identities redacted where policy requires -->

### Create the Cortex Agent MCP server {#create-cortex-agent-mcp-server}

1. Obtain the approved MCP server database, schema, and name, and the MCP tool name, title, and description from the application owner.
2. Confirm that the approved MCP database and schema already exist.
3. If either object is absent, have the Snowflake object or security owner create it through your organization's approved process.
4. Retain the resulting MCP database and schema names.
5. Obtain the approved `<mcp_server_creator_role>` name from the security owner.
6. Confirm that `<mcp_server_creator_role>` is assigned to the Snowflake user who will create the MCP server.
7. Have the security owner grant the server-creator role access to the MCP namespace and existing Cortex Agent:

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

8. Form and record the fully qualified Cortex Agent identifier as `<cortex_agent_fqn> = <agent_database>.<agent_schema>.<agent_name>`.
9. Switch to `<mcp_server_creator_role>`.
10. Run:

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

11. Retain the exact MCP database, schema, and server name.
12. Ask the account or network security owner whether the Snowflake account uses PrivateLink.
13. Select your user name.
14. Select **Connect a tool to Snowflake**.
15. In the **Account Details** dialog, copy **Account/Server URL**.
16. If the account uses PrivateLink, have the account or network security owner confirm that the copied Account/Server hostname is the public hostname, not the PrivateLink hostname.
17. For `<account_url>`, use the confirmed public Account/Server hostname from the copied value without the leading `https://` or a trailing `/`. `USE_PRIVATELINK_FOR_AUTHORIZATION_ENDPOINT = TRUE` affects browser authorization, not the public MCP Server URL.
18. Form the account-specific MCP Server URL:

   ```
   https://<account_url>/api/v2/databases/<mcp_database>/schemas/<mcp_schema>/mcp-servers/<mcp_server_name>
   ```

19. Retain the URL for Speakeasy setup.

<!-- screenshot: the approved CORTEX_AGENT_RUN specification and successful result, with the Cortex Agent's three-part identifier visible and organization-sensitive names redacted where policy requires -->

### Grant access to the MCP server {#grant-mcp-server-access}

With the security owner role, run:

```sql
GRANT USAGE ON DATABASE <mcp_database>
  TO ROLE <mcp_access_role>;

GRANT USAGE ON SCHEMA <mcp_database>.<mcp_schema>
  TO ROLE <mcp_access_role>;

GRANT USAGE ON MCP SERVER <mcp_database>.<mcp_schema>.<mcp_server_name>
  TO ROLE <mcp_access_role>;
```

If authorization succeeds but initialization fails, confirm the user's `DEFAULT_ROLE`, `DEFAULT_WAREHOUSE`, role assignment, and warehouse `USAGE`. If the MCP server is visible but the Agent tool cannot run, confirm `SNOWFLAKE.CORTEX_AGENT_USER`, Cortex Agent `USAGE`, parent namespace `USAGE`, and every privilege required by the agent's configured tools. If the Agent uses Cortex Analyst tools, also confirm `SNOWFLAKE.CORTEX_ANALYST_USER`.

<!-- screenshot: successful MCP namespace and server grants -->

### Create the OAuth integration {#create-oauth-integration}

> **Before you continue:** Confirm that each connecting user's `DEFAULT_ROLE` is the non-privileged `<mcp_access_role>`. Snowflake blocks `ACCOUNTADMIN`, `SECURITYADMIN`, `GLOBALORGADMIN`, and `ORGADMIN` from custom Snowflake OAuth by default, even when listed in `ALLOWED_ROLES_LIST`.

1. Obtain the approved integration name.
2. Ask the account or network security owner whether the Snowflake account uses PrivateLink.
3. Switch to `ACCOUNTADMIN`, or an organization-approved delegated role with global `CREATE INTEGRATION`.
4. For a PrivateLink account, add `USE_PRIVATELINK_FOR_AUTHORIZATION_ENDPOINT = TRUE` on a new line immediately before `ALLOWED_ROLES_LIST`.
5. Run:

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

6. Keep this exact integration-owner role selected for [Copy the OAuth credentials](#copy-oauth-credentials).

An unquoted integration name is stored in uppercase. Retain that case-sensitive uppercase name for the next step.

<!-- screenshot: the statement and successful result; no credential appears -->

### Copy the OAuth credentials {#copy-oauth-credentials}

Do not capture the result because it exposes secrets.

1. Still using the role that created and owns the integration, run:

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

2. Use the uppercase, case-sensitive integration name in single quotes.
3. Copy the result cell under `OAUTH_CLIENT_ID` as **Client ID**.
4. Copy the result cell under `OAUTH_CLIENT_SECRET` as **Client Secret**.
5. Store both values in the approved password manager.
6. Switch away from the integration-owner role.

If either cell shows `NULL`, rerun the query with the uppercase keys exactly as shown. Snowflake matches these key names case-sensitively.

Snowflake returns the credentials as one JSON string with uppercase keys. If you run `SYSTEM$SHOW_OAUTH_CLIENT_SECRETS` on its own, the single result cell looks like this, with values redacted:

```json
{"OAUTH_CLIENT_SECRET_2":"REDACTED_SECONDARY_SECRET","OAUTH_CLIENT_SECRET":"REDACTED_CLIENT_SECRET","OAUTH_CLIENT_ID":"REDACTED_CLIENT_ID"}
```

| Snowflake key | Speakeasy field |
| --- | --- |
| `OAUTH_CLIENT_ID` | **Client ID** |
| `OAUTH_CLIENT_SECRET` | **Client Secret** |
| `OAUTH_CLIENT_SECRET_2` | Not used. Do not use this secondary secret for initial setup. |

<!-- screenshot-exception: the result exposes secrets and must not be captured -->
