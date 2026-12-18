---
research_version: 1
slug: salesforce
researched_at: 2026-12-18T03:17:10Z
---

# Salesforce — Research Dossier

## Server facts

- **Guide scope:** the Speakeasy catalogue currently offers the production and
  sandbox variants of SObject Reads, SObject Mutations, SObject Deletes,
  SObject All, Data 360, Headless 360 (Beta), and Tableau Next. Salesforce now
  documents additional standard servers, but this guide must not offer
  endpoints that the catalogue entry does not offer.
- **Transport:** remote HTTP (`streamable-http`). Salesforce's Postman guide
  selects **HTTP**, rather than STDIO, for these endpoints.
- **Authentication:** per-user OAuth 2.0 Authorization Code with PKCE. For a
  new connection, an administrator registers the MCP client as an agent in the
  **Headless Toolkit App**. Salesforce creates and configures an External Client
  App in the background. A manually created External Client App can't be used
  for a new Salesforce Hosted MCP Server connection.
- **Legacy authentication:** an existing manually created External Client App
  with the `mcp_api` scope continues to work until December 8, 2027. Salesforce
  blocks this legacy path after that date. The May 2026 Claude article and the
  generic External Client App articles describe the superseded manual path;
  they are not instructions for a new setup.
- **Hosted-client credentials:** on **Agent Identity**, open the registered
  agent and select **Consumer Key and Secret**. Salesforce says a provider
  (hosted) MCP client needs both values. The Consumer Key is the Speakeasy
  **Client ID** and the Consumer Secret is the Speakeasy **Client secret**.
- **OAuth redirect and scopes:** enter `{{ gram.oauth.callback_url }}` in the
  registered agent's **Redirect URL**. Configure the Speakeasy outbound OAuth
  client with `mcp_api refresh_token`. Production authorization uses
  `https://login.salesforce.com`; sandbox authorization uses
  `https://test.salesforce.com`.
- **Permissions:** the administrator who registers the agent needs the
  **Manage Headless Toolkit** permission set, which includes **Access Headless
  Toolkit**, **Manage Agent Identity**, and **View Agent Observability**.
- **Billing gate:** usage-based billing must be enabled before an agent can be
  registered in a production org. Salesforce directs administrators to their
  account executive to enable it. A sandbox or other non-production org can be
  used without usage-based billing.
- **Availability:** standard servers are disabled by default. From **Setup**,
  use **Quick Find** to open **MCP Servers** under **API Catalog**, enable the
  selected server, and allow up to two minutes for activation. The dedicated
  Headless 360 reference gives the more specific path **Setup** > **Quick Find**
  > `MCP Servers` > **MCP Servers** > `headless-360` > **Activate**.
- **Authorization model:** every tool call runs as the signed-in Salesforce
  user and remains constrained by that user's field-level security, object
  permissions, sharing rules, profile, and permission sets.
- **Org gate:** the org must have API access and show Hosted MCP Servers in
  **Setup**. The April 2026 announcement describes Enterprise Edition and
  above. Current troubleshooting also names Developer, Enterprise, and
  Professional with API access as API-eligible examples, without promising
  Hosted MCP availability for every lower edition. Confirm **MCP Servers** is
  present under **API Catalog** before starting.

## Current endpoint catalogue and setup gates {#endpoint-reference}

| Server | Production URL | Sandbox URL | Setup-specific facts |
| --- | --- | --- | --- |
| SObject Reads | `https://api.salesforce.com/platform/mcp/v1/platform/sobject-reads` | `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/sobject-reads` | Read, query, search, and relationship traversal; no record changes. |
| SObject Mutations | `https://api.salesforce.com/platform/mcp/v1/platform/sobject-mutations` | `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/sobject-mutations` | Read, create, and update; no delete. |
| SObject Deletes | `https://api.salesforce.com/platform/mcp/v1/platform/sobject-deletes` | `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/sobject-deletes` | Identify and delete; no create or update. |
| SObject All | `https://api.salesforce.com/platform/mcp/v1/platform/sobject-all` | `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/sobject-all` | Full create, read, update, delete, query, and search. |
| Data 360 | `https://api.salesforce.com/platform/mcp/v1/data/data360` | `https://api.salesforce.com/platform/mcp/v1/data/sandbox/data360` | Data 360 license and API v66.0+. **Manage Data 360** for configuration operations or **View Data 360** for read-only operations. Calls consume underlying Connect API limits and Flex Credits. |
| Headless 360 (Beta) | `https://api.salesforce.com/platform/mcp/v1/platform/headless-360` | `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/headless-360` | API v67.0+ and Beta Services Terms. Salesforce is replacing this server with Salesforce MCP Server and will retire Headless 360 on March 8, 2027. Do not start a new integration on this beta endpoint. |
| Tableau Next | `https://api.salesforce.com/platform/mcp/v1/analytics/tableau-next` | `https://api.salesforce.com/platform/mcp/v1/sandbox/analytics/tableau-next` | Tableau Next entitlement. Concierge must be enabled for Analytics Q&A. Tableau user permissions, semantic-model definitions, and Trust Layer protections apply. |

Salesforce also supports My Domain endpoint forms. The current Speakeasy
catalogue entry offers only the standard URLs above, so the guide doesn't ask
readers to substitute a My Domain endpoint. My Domain remains useful as the
OAuth issuer when the org blocks `login.salesforce.com` or
`test.salesforce.com`.

## Credential flow

### Prepare Salesforce {#prepare-salesforce}

Use a Salesforce production or sandbox org with API access and Hosted MCP
Servers available. For production, enable usage-based billing. For any org,
assign the registering administrator **Manage Headless Toolkit**.

### Open Salesforce Setup {#open-salesforce-setup}

Open **Setup**, enter `MCP Servers` in **Quick Find**, and select **MCP Servers**
under **API Catalog** to confirm the feature is available.

### Enable the selected MCP server {#enable-sobject-server}

Choose the least-privileged server that meets the approved use case. Enable it
from **MCP Servers** and wait up to two minutes.

### Register the agent {#register-agent}

Prepare the org for the Headless Toolkit App and register the third-party agent
there. The linked Salesforce Help pages are the authority for the intermediate
wizard. They returned a loading/CAPTCHA shell during this refresh, so the guide
does not invent unverified button labels. During registration, put
`{{ gram.oauth.callback_url }}` in **Redirect URL**.

### Copy the agent credentials {#copy-agent-credentials}

On **Agent Identity**, open the registered agent, select **Consumer Key and
Secret**, reauthenticate, and copy both credentials. In Speakeasy, add only the
endpoint enabled in Salesforce and select **User Identity**. Configure a manual
outbound OAuth client with the Consumer Key, Consumer Secret, and
`mcp_api refresh_token`.

### My Domain {#salesforce-my-domain}

Use the target org's My Domain when standard production or sandbox Salesforce
login is blocked. Salesforce documents finding it under **Setup** > **Quick
Find** > **My Domain** > **My Domain**, and the guided setup accepts Salesforce
Setup or Lightning URLs that normalize to the supported login domain. Production
domains use `<domain>.my.salesforce.com`; sandbox domains use
`<domain>--<sandbox>.sandbox.my.salesforce.com`; Developer Edition domains use
`<domain>.develop.my.salesforce.com` with the guided setup's **Production** org
type. **Salesforce Domain (optional)** can remain blank to use the standard
login host. The catalogue remotes remain the standard endpoint forms. Before
the first sign-in, log out of other Salesforce orgs in the default browser,
sign in only to the target org, and leave that session open.

## Speakeasy setup facts

- Add the **Salesforce** catalogue entry, select only the approved production
  or sandbox endpoint, and use **User identity**. The Salesforce provider setup
  opens automatically and guides the administrator through org/server choice,
  agent registration, both credential values, sign-in, and connection testing.
- Production endpoints normally use issuer `https://login.salesforce.com`;
  sandbox endpoints use `https://test.salesforce.com`. The Salesforce guided
  setup accepts a valid My Domain when the standard login host is blocked.
- For credential recovery, use **Settings > Sign-in > Credentials**. Choose
  **Each person's own account** and **New from scratch**, verify the issuer,
  then enter both **Client ID** and **Client secret**, the callback
  `{{ gram.oauth.callback_url }}`, and scopes `mcp_api refresh_token`.
- If setup is complete but the server remains disabled, open **Settings >
  General > Availability**, choose **Enabled**, and select **Save**.
- A person completes Salesforce authorization the first time they use the
  server. The signed-in user's Salesforce permissions govern the session.

## Failure and recovery

- A connection failure with valid OAuth commonly means the selected MCP server
  isn't enabled, the endpoint uses the wrong production/sandbox form, or the
  org lacks API access.
- If authorization opens the wrong org, sign out of every Salesforce org in the
  default browser, sign in only to the intended org, and retry.
- If a production administrator can't register an agent, confirm usage-based
  billing and **Manage Headless Toolkit** before changing OAuth settings.
- Never expose the Consumer Secret in screenshots, tickets, commands, or logs.

## Contradictions resolved

- Older ticket sources describe manually creating an External Client App and
  omitting its secret. The current hosted-MCP setup and client-connection pages
  are more specific: new connections register an agent, and hosted provider
  clients use both credentials. The guide follows the current specific pages.
- The standard-server inventory now includes servers absent from the Speakeasy
  catalogue. The guide continues to offer exactly the catalogue endpoints and
  records the expansion rather than inventing an unsupported install path.
- The dedicated Headless 360 reference still describes its beta endpoint, but
  now says Salesforce MCP Server replaces it and gives a March 8, 2027
  retirement date. The guide retains the catalogue endpoint, marks it as a
  migration-only legacy choice, and does not recommend it for a new setup.

## Research limitations

- All 23 ticketed Salesforce pages were re-read on the refresh date. Direct
  automated requests received Salesforce edge/WAF 403 responses; the public
  pages were substantively readable through a text renderer.
- The linked Salesforce Help pages for preparing the Headless Toolkit App and
  registering a third-party agent returned only loading/CAPTCHA shells. Current
  developer documentation confirms the app, permission set, registration
  requirement, Redirect URL, Agent Identity credential path, and credential
  labels, but not every intermediate wizard label.
- No authenticated Salesforce org, agent registration, OAuth exchange, or live
  Speakeasy connection was performed.
