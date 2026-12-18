---
setup_version: 1
---

# Connect Salesforce to Speakeasy

You’ll need:

- An API-enabled Salesforce production or sandbox org where Hosted MCP Servers
  are available.
- An administrator with the **Manage Headless Toolkit** permission set. It
  includes **Access Headless Toolkit**, **Manage Agent Identity**, and **View
  Agent Observability**.
- Usage-based billing enabled for a production org. Salesforce allows agent
  registration without usage-based billing in a sandbox or other non-production
  org.
- Approval for the Salesforce data and actions the selected server exposes.

Use the same org for agent registration and the MCP connection. This guide does
not cover scratch orgs or legacy manually created External Client Apps.

## Choose a setup method

- [**Guided setup (recommended)**](speakeasy.md#guided-setup) walks you through
  configuration in Speakeasy and shows you what to configure in Salesforce.
- **Manual setup**. Complete the Salesforce steps below, then [add the server
  and configure its identity](speakeasy.md#add-server-in-speakeasy).

## Prepare Salesforce {#prepare-salesforce}

### Open Salesforce Setup {#open-salesforce-setup}

1. Open **Setup**.
2. In **Quick Find**, enter `MCP Servers`.
3. Select **MCP Servers** under **API Catalog**.
4. Confirm Hosted MCP Servers are available in the target org.

<!-- screenshot: Salesforce Setup with MCP Servers selected under API Catalog -->

If you are using production, confirm usage-based billing is enabled before
continuing. Salesforce directs customers to their account executive to enable
it. If production isn't ready, use a sandbox or other non-production org for
testing.

### Choose and enable an MCP server {#enable-sobject-server}

Choose the least-privileged server that meets your team's approved use case in
the [endpoint reference](#endpoint-reference).

1. On **MCP Servers**, find the approved server.
2. Enable it. For Headless 360, find `headless-360` and select **Activate**.
3. Record the matching production or sandbox URL from the endpoint reference.
4. Wait up to two minutes for the server to become active.

<!-- screenshot: MCP Servers under API Catalog showing the selected server and its enable control -->

Headless 360 is a beta server that Salesforce will retire on March 8, 2027. Do
not choose it for a new integration. If you already depend on it, plan a
migration to Salesforce MCP Server before the retirement date; that replacement
isn't yet offered by the Speakeasy catalogue entry.

### Register the agent {#register-agent}

Salesforce no longer supports manually creating an External Client App for a
new Hosted MCP Server connection. Registering an agent in the **Headless
Toolkit App** creates and configures the External Client App for you.

1. Confirm the registering administrator has **Manage Headless Toolkit**.
2. Follow Salesforce's [Prepare Your Org](https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_org_prep.htm&type=5)
   instructions for the Headless Toolkit App.
3. In the **Headless Toolkit App**, follow Salesforce's [Register Third-Party
   Agents](https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_register_third_party_agents.htm&type=5)
   instructions.
4. When registration asks for **Redirect URL**, enter:

   ```
   {{ gram.oauth.callback_url }}
   ```

5. Finish registration for the same org where you enabled the MCP server.

The linked Salesforce Help pages control the intermediate registration wizard.
Use their current labels rather than looking for **External Client App Manager**
or **New External Client App**.

<!-- screenshot-exception: Salesforce Help did not expose the intermediate Headless Toolkit registration screens during research; capture the current wizard and redact any credentials -->

### Copy the agent credentials {#copy-agent-credentials}

1. On **Agent Identity**, open the registered agent.
2. Select **Consumer Key and Secret**.
3. Reauthenticate when Salesforce prompts you.
4. Copy **Consumer Key**. You will use it as the Speakeasy **Client ID**.
5. Copy **Consumer Secret**. You will use it as the Speakeasy **Client secret**.

Store the Consumer Secret securely. Do not put either credential in screenshots,
tickets, commands, or logs.

<!-- screenshot-exception: the credential screen contains secrets; do not capture it -->

Existing manually created External Client Apps with the `mcp_api` scope keep
working only until December 8, 2027. Salesforce blocks that legacy path after
the cutoff. Register an agent instead of creating or reusing a manual app for a
new connection.

Continue to [Speakeasy setup](speakeasy.md#add-server-in-speakeasy) with the
selected URL, Consumer Key, and Consumer Secret.

## My Domain {#salesforce-my-domain}

For guided setup, use the My Domain login for the Salesforce org that hosts the
agent and MCP server. Production domains use `<domain>.my.salesforce.com`.
Sandbox domains use `<domain>--<sandbox>.sandbox.my.salesforce.com`. For
Developer Edition orgs that use `<domain>.develop.my.salesforce.com`, select
**Production**. You can paste a Salesforce Setup or Lightning URL when it
resolves to one of these My Domain formats. Leave **Salesforce Domain
(optional)** blank to use the standard login for the selected environment.

## Endpoint reference {#endpoint-reference}

Copy the production or sandbox URL for your selected server. It must match the
org where you registered the agent and enabled the server.

**SObject Reads (`sobject-reads`)**

Discovery, query, search, and relationship traversal; no record changes.

- Production: `https://api.salesforce.com/platform/mcp/v1/platform/sobject-reads`
- Sandbox: `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/sobject-reads`

**SObject Mutations (`sobject-mutations`)**

Read, create, and update records; no deletes.

- Production: `https://api.salesforce.com/platform/mcp/v1/platform/sobject-mutations`
- Sandbox: `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/sobject-mutations`

**SObject Deletes (`sobject-deletes`)**

Identify and delete records; no creates or updates.

- Production: `https://api.salesforce.com/platform/mcp/v1/platform/sobject-deletes`
- Sandbox: `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/sobject-deletes`

**SObject All (`sobject-all`)**

Create, read, update, delete, query, and search records.

- Production: `https://api.salesforce.com/platform/mcp/v1/platform/sobject-all`
- Sandbox: `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/sobject-all`

**Data 360 (`data360`)**

Query data and change customer-data configuration. Requires a Data 360 license,
API v66.0+, and **Manage Data 360** for configuration operations or **View Data
360** for read-only operations. Calls consume underlying Connect API limits and
Flex Credits.

- Production: `https://api.salesforce.com/platform/mcp/v1/data/data360`
- Sandbox: `https://api.salesforce.com/platform/mcp/v1/data/sandbox/data360`

**Headless 360 (Beta) (`platform/headless-360`)**

Broad Setup and platform operations. Requires API v67.0+ and is governed by
Salesforce Beta Services Terms. Salesforce will retire it on March 8, 2027 and
replace it with Salesforce MCP Server. Do not start a new integration on this
endpoint.

- Production: `https://api.salesforce.com/platform/mcp/v1/platform/headless-360`
- Sandbox: `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/headless-360`

**Tableau Next (`analytics/tableau-next`)**

Semantic-model and analytics access. Confirm the org has Tableau Next and enable
Concierge for Analytics Q&A. Salesforce applies Tableau user permissions,
semantic-model definitions, and Trust Layer protections.

- Production: `https://api.salesforce.com/platform/mcp/v1/analytics/tableau-next`
- Sandbox: `https://api.salesforce.com/platform/mcp/v1/sandbox/analytics/tableau-next`

Calls remain subject to the signed-in user's Salesforce permissions. If the
connection fails with valid credentials, confirm the selected server is enabled,
the URL matches the selected server and org type, and the org has API access.
