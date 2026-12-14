---
research_version: 1
slug: bamboohr
researched_at: "2026-12-14T03:20:00Z"
---

# BambooHR — Research Dossier

## Server facts

- BambooHR documents its hosted MCP server as a beta service at `https://{your-subdomain}.bamboohr.com/api/mcp`. The subdomain is the part before `.bamboohr.com` in the organization's BambooHR URL, and the transport is streamable HTTP. There is nothing to install locally. [S1, observed 2026-12-14]
- Each BambooHR account has its own endpoint. A placeholder tenant does not establish live discovery, so no tenant endpoint was probed for this guide. [S1, observed 2026-12-14]
- The server publishes protected-resource metadata at `https://{your-subdomain}.bamboohr.com/.well-known/oauth-protected-resource/api/mcp` and authorization-server metadata at `https://{your-subdomain}.bamboohr.com/.well-known/oauth-authorization-server`. The documented issuer is `https://{your-subdomain}.bamboohr.com`; its authorization endpoint is `/authorize.php?request=authorize&v=2`, its token endpoint is `/token.php?request=token`, and it uses the OAuth authorization-code flow. Live discovery against an installable tenant was not verified. [S1, S2, observed 2026-12-14]
- BambooHR does not support dynamic client registration. An administrator must create an application in the BambooHR developer portal, register the redirect URI, and copy the Client ID and client secret. Applications cannot currently be created inside the BambooHR product. [S1, S2, observed 2026-12-14]
- The application must request `mcp` and the entity scopes its integration needs. BambooHR gives `employees`, `time_off`, `payroll`, and `benefits` as examples. Request `offline_access` when the connection needs refresh tokens. [S1, S2, observed 2026-12-14]
- Access follows the signed-in person's existing BambooHR permissions. The MCP server cannot grant access that person does not already have. [S1, observed 2026-12-14]
- BambooHR says the **AI Connectors** app gate currently applies to its Claude and ChatGPT connectors and is being extended to MCP access more broadly. Administrators should plan for the gate to apply to this connection. [S1, observed 2026-12-14]

## Credential flow

1. A BambooHR administrator opens **Settings**, then **Apps**, enables **AI Connectors**, and selects an audience under **Give access to**. The documented choices are **admins only**, **specific access levels**, and **all employees**. [S1, S3, observed 2026-12-14]
2. The administrator identifies the organization's BambooHR subdomain from its sign-in URL. [S1, S2, observed 2026-12-14]
3. The administrator creates a free BambooHR developer portal account, creates an application, and registers `{{ gram.oauth.callback_url }}` as the redirect URI. The redirect URI in authorization and token requests must match the registered value exactly, including capitalization and a trailing slash. [S1, S2, observed 2026-12-14]
4. The application requests `mcp`, `offline_access`, and only the entity scopes approved for the connection. [S1, S2, observed 2026-12-14]
5. In guided setup, the Speakeasy administrator enters the subdomain, Client ID, and client secret. Setup replaces the disabled-only temporary endpoint with `https://{subdomain}.bamboohr.com/api/mcp` before OAuth or connection testing. [S1, S4, observed 2026-12-14]
6. Each person signs in on BambooHR's login screen and approves the requested access. Tokens carry that person's existing permissions. [S1, observed 2026-12-14]
7. The connection test initializes the server and lists tools without invoking them. For a later non-mutating check, BambooHR classifies `calculate_date` as a utility with no data access; `list_fields` is a read tool. [S1, observed 2026-12-14]

## Console walkthrough

### Enable AI Connectors {#enable-ai-connectors}

- Prerequisite: a BambooHR administrator. [S1, S3, observed 2026-12-14]
- Open **Settings > Apps**, find **AI Connectors**, and enable it. [S1, S3, observed 2026-12-14]
- Under **Give access to**, choose **admins only**, **specific access levels**, or **all employees** according to the organization's policy. Include every access level that should use this connection. [S3, observed 2026-12-14]
- BambooHR describes this as the current gate for its prebuilt connectors and says broader MCP enforcement is in progress. [S1, observed 2026-12-14]
- Screenshot note: show Settings > Apps with AI Connectors enabled and the selected audience; obscure organization details. [S3, observed 2026-12-14]

### Register the OAuth application {#register-oauth-application}

- Open BambooHR's developer portal login page and create a free account if needed. [S2, observed 2026-12-14]
- Create an application. BambooHR's public documentation does not publish stable developer-portal navigation or button labels beyond this action. [S1, S2, observed 2026-12-14]
- Register `{{ gram.oauth.callback_url }}` as the redirect URI. It must match exactly during authorization and token exchange. [S2, observed 2026-12-14]
- Request `mcp`, `offline_access`, and only approved entity scopes. [S1, S2, observed 2026-12-14]
- Copy the Client ID and client secret. Treat the secret as a password. [S1, S2, observed 2026-12-14]
- Screenshot note: show the BambooHR application with redirect URI and scopes; redact the Client ID and client secret. [S1, S2, observed 2026-12-14]

### Authorize and check the connection {#authorize-and-check}

- After the administrator completes Speakeasy setup, each person starts BambooHR sign-in, signs in on BambooHR's page, reviews the requested access, and approves it. [S1, observed 2026-12-14]
- In guided setup, run **Test connection**. The test initializes the server and lists available tools without calling a tool. [S4, observed 2026-12-14]
- If an additional non-mutating check is required, ask the connected client to calculate a date with `calculate_date`, which BambooHR classifies as a no-data utility. A read-only metadata alternative is `list_fields`. [S1, observed 2026-12-14]
- Screenshot note: show a successful connection test with credential values and organization details obscured. [S4, observed 2026-12-14]

## Speakeasy transclusion

- Use the account-specific endpoint and manual OAuth client flow. [S1, S2, observed 2026-12-14]
- The paired catalogue wizard is the recommended path: it collects the subdomain before replacing a disabled-only temporary endpoint, then saves the manually registered OAuth client, signs in, and tests the connection. The paired-wizard publication rule requires the `guided-setup` section even though the written manual fallback remains a tenanted custom remote. [S4, observed 2026-12-14]
- The manual fallback uses **Hosted remotely** because the endpoint is tenant-specific. Paste `https://<SUBDOMAIN>.bamboohr.com/api/mcp` into **MCP server URL**, select **Verify connectivity** if prompted, choose **User identity**, and select **Save**. Do not add catalog endpoint selection, Guardrails, or completion controls to this path. [S4, observed 2026-12-14]
- For recovery, open **Settings > Sign-in > Credentials**. Keep an enabled credential that matches this server and the issuer `https://<SUBDOMAIN>.bamboohr.com`, or use **Turn on** if it is disabled. Otherwise select **Add credential**, enter a recognizable **Name**, choose **Each person's own account**, keep **New from scratch**, choose **Manual** if **Client type** appears, and enter the Client ID and client secret produced by `external.md#register-oauth-application`. Configure `mcp`, `offline_access`, and only the approved entity scopes. Manual registration is documented but live sign-in was not verified. [S1, S2, S4, observed 2026-12-14]
- Register `{{ gram.oauth.callback_url }}` exactly in BambooHR. If setup is complete and the server remains disabled, open **Settings > General > Availability**, choose **Enabled**, select **Save**, and select **Continue** if prompted. Each person signs in when first prompted. [S2, S4, observed 2026-12-14]
- Fixed anchors: `guided-setup`, `add-server-in-speakeasy`, and `connect-speakeasy-credentials`. [S4, observed 2026-12-14]

## Open questions and limitations

- BambooHR's public documentation says the AI Connectors audience gate is being extended beyond the prebuilt connectors; it does not state that the rollout is complete for every custom MCP client. The guide has administrators configure it as forward-compatible preparation rather than claiming universal enforcement. [S1, observed 2026-12-14]
- The public developer documentation does not expose stable developer-portal field labels or a detailed navigation path for creating an application. The guide uses only the documented actions and avoids invented controls. [S1, S2, observed 2026-12-14]
- Live sign-in, client creation, and authenticated tool discovery were not verified because no BambooHR tenant or developer credentials were available. [observed 2026-12-14]

## Sources

- **S1.** BambooHR, [MCP Server](https://documentation.bamboohr.com/docs/mcp-server), official provider documentation, observed 2026-12-14. Establishes beta status, tenant endpoint, transport, OAuth discovery, manual registration, scopes, access model, admin gate, and tool classifications.
- **S2.** BambooHR, [Getting Started With The API](https://documentation.bamboohr.com/docs/getting-started), official provider documentation, observed 2026-12-14. Establishes developer portal account and application creation, Client ID and secret, company-domain format, exact redirect-URI matching, authorization-code flow, and `offline_access` behavior.
- **S3.** BambooHR, [ChatGPT Connector](https://documentation.bamboohr.com/docs/chatgpt-connector), official provider documentation, observed 2026-12-14. Establishes **Settings > Apps**, **AI Connectors**, and the audience choices.
- **S4.** Repository doctrine, `doctrine/speakeasy-setup.md`, observed 2026-12-14. Establishes Speakeasy navigation, identity mode, guided setup, and connection-test behavior.
