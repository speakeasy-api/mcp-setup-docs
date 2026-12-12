---
research_version: 1
slug: lattice
researched_at: "2026-12-11T00:47:16Z"
---

# Lattice — Research Dossier

## Server facts

- Lattice operates one hosted, streamable HTTP MCP endpoint at `https://api.latticehq.com/mcp`. Lattice documents this URL for custom connections. [S1, observed 2026-12-11]
- The endpoint requires OAuth 2.0. An unauthenticated probe returned `401` with `WWW-Authenticate: Bearer resource_metadata="https://api.latticehq.com/.well-known/oauth-protected-resource/mcp"`. That protected-resource metadata names `https://api-auth.latticehq.com` as its authorization server. Authorization-server discovery publishes `https://api-auth.latticehq.com/oauth2/auth` and `https://api-auth.latticehq.com/oauth2/token`, supports S256 PKCE, does not advertise CIMD, and has no dynamic client registration endpoint. The working registration choice is therefore **Manual**. [S4, observed 2026-12-11]
- Lattice's custom-server documentation publishes the same authorization and token URLs and says the custom client must use a Client ID created in Lattice. [S1, observed 2026-12-11]
- Lattice says MCP uses each person's Lattice login and limits access to that person's existing Lattice permissions. [S2, observed 2026-12-11]
- Creating the custom server requires **Lattice Integrations Admin** access. Configuring the AI system generally also requires administrative access to that system. [S1, observed 2026-12-11]
- Lattice integrations are disabled by default, and a Lattice admin must allow an AI client under **Admin > Platform > MCP Integrations** before employees can connect. The troubleshooting article names Claude, ChatGPT, and Slack; it does not say whether a newly created custom MCP server appears there as a separately allowlisted client. [S3, observed 2026-12-11]

## Credential flow

1. A Lattice Integrations Admin opens **Admin > Platform > MCP Server** and selects **Add MCP Server**. A custom server represents one AI system, and Lattice recommends naming it after that system. [S1, observed 2026-12-11]
2. Lattice displays a **Client ID** and can display a **Client Secret**. The Client ID is needed in the Speakeasy AI Control Plane. Lattice says browser-based PKCE clients do not need a secret; its secret is optional and shown only once. Speakeasy can therefore use the public-client flow without a secret. [S1, S2, observed 2026-12-11]
3. Before completing the Lattice server, the admin registers `{{ gram.oauth.callback_url }}` as its redirect URL. Lattice permits multiple redirect URLs, added individually. [S1, observed 2026-12-11]
4. In the Speakeasy AI Control Plane, the admin adds Lattice from the MCP Catalog, uses **User Identity**, selects the discovered issuer `https://api-auth.latticehq.com`, selects **Manual**, enters the Client ID, leaves **Client secret** blank, and enters the documented scopes as one space-separated string. [S1, S2, S4, observed 2026-12-11]
5. Lattice documents these scopes: `offline_access`, `mcp:employees.read`, `mcp:feedback.read`, `mcp:feedback.write`, `mcp:goals.read`, `mcp:goals.write`, `mcp:grow.read`, `mcp:meetings.read`, `mcp:reviews.read`, `mcp:reviews.write`, `mcp:surveys.read`, `mcp:updates.read`, and `mcp:updates.write`. The troubleshooting page says omitting `offline_access` can force daily reauthentication. [S1, S3, observed 2026-12-11]
6. Each user initiates the connection, signs in to Lattice, reviews the requested permissions, and selects **Allow**. [S1, observed 2026-12-11]

## Console walkthrough

### Create the custom server {#create-custom-server}

- Prerequisite: **Lattice Integrations Admin** access. [S1, observed 2026-12-11]
- Open **Admin > Platform > MCP Server**, select **Add MCP Server**, and name the server for the connected AI system. [S1, observed 2026-12-11]
- Copy the **Client ID**. Do not create or copy a Client Secret for this browser-based PKCE connection. Lattice says a secret is not required for that client type. [S1, S2, observed 2026-12-11]
- Select **Done, I've copied my credentials**. Add `{{ gram.oauth.callback_url }}` as a redirect URL, then select **Add** and **Complete**. [S1, observed 2026-12-11]
- The exact name-entry control is visible in Lattice's creation flow but is not reproduced in the article text; instruct the reader to use the name control shown after **Add MCP Server**. [S1, observed 2026-12-11]

### Allow the integration {#allow-integration}

- Open **Admin > Platform > MCP Integrations**. If the Speakeasy custom connection appears in the AI-client list, select **Allowed** beside it. Only Lattice admins can change this setting. [S3, observed 2026-12-11]
- This is conditional because the public troubleshooting article documents the allowlist for named client integrations but does not confirm how a custom server is represented. [S3, observed 2026-12-11]

### Authorize your account {#authorize-account}

- After the Speakeasy admin enables the server, each user starts the connection from their AI system, signs in to Lattice, reviews permissions, and selects **Allow**. [S1, observed 2026-12-11]
- A successful connection can be checked by asking `Who am I in Lattice?`; Lattice says the MCP should return the signed-in person's name. [S2, observed 2026-12-11]
- If authentication fails, verify the redirect URL, remote MCP URL, and Client ID. Lattice calls these the most common configuration errors. [S1, S2, observed 2026-12-11]

## Speakeasy setup

Render the canonical `doctrine/speakeasy-setup.md` catalog path with these values:

- Add-server path: find **Lattice** in the MCP Catalog (`speakeasy_add_server: catalog`).
- Catalog remote URL: `https://api.latticehq.com/mcp`.
- Identity mode: **User Identity**.
- OAuth probe: `401` with PRM challenge; issuer `https://api-auth.latticehq.com`; CIMD absent; DCR absent; registration is **Manual**. [S4, observed 2026-12-11]
- Credential: Client ID from [Create the custom server](#create-custom-server). Leave **Client secret** blank because this connection uses PKCE. [S1, S2, S4, observed 2026-12-11]
- Scope string: `offline_access mcp:employees.read mcp:feedback.read mcp:feedback.write mcp:goals.read mcp:goals.write mcp:grow.read mcp:meetings.read mcp:reviews.read mcp:reviews.write mcp:surveys.read mcp:updates.read mcp:updates.write`. [S1, S3, observed 2026-12-11]
- Redirect URI was registered as `{{ gram.oauth.callback_url }}` during external setup.
- First-use behavior: each person signs in to Lattice and selects **Allow**. [S1, observed 2026-12-11]

### Add the server in Speakeasy {#add-server-in-speakeasy}

Use the fixed catalog installation steps and values above.

### Connect your credentials {#connect-speakeasy-credentials}

Use the fixed Manual OAuth identity steps and values above, then enable the MCP server under **Settings > Danger Zone > Server Availability**.

## Open questions

### Operator decisions

None.

### Research limitations

- The supplied Zendesk URL, `https://lattice.zendesk.com/hc/en-us/articles/43025108470935-Troubleshoot-missing-MCP-tools-or-permissions`, returned a Cloudflare interstitial on 2026-12-11. Lattice now publishes the article at the official Help Center URL in S3; that migrated copy supplied the facts used here.
- Public documentation does not confirm whether a custom MCP server must be separately set to **Allowed** under **MCP Integrations**, or what label represents it there. The guide makes that check conditional rather than inventing a label.
- The public article text does not expose the exact label of the name field in the custom-server creation flow. The operation and recommended value are documented, so the guide refers to the visible name control.

## Provenance

- **S1 — Set up a Custom Lattice MCP Server.** Official Lattice Help Center. https://help.lattice.com/en-us/articles/15810611-set-up-a-custom-lattice-mcp-server — observed 2026-12-11.
- **S2 — Lattice MCP Server FAQs.** Official Lattice Help Center. https://help.lattice.com/en-us/articles/15850155-lattice-mcp-server-faqs — observed 2026-12-11.
- **S3 — Troubleshoot missing MCP tools or permissions.** Official Lattice Help Center migrated article. https://help.lattice.com/en-us/articles/16774070-troubleshoot-missing-mcp-tools-or-permissions (supplied legacy locator: https://lattice.zendesk.com/hc/en-us/articles/43025108470935-Troubleshoot-missing-MCP-tools-or-permissions) — observed 2026-12-11.
- **S4 — OAuth endpoint probe.** `mise run probe-mcp-oauth -- https://api.latticehq.com/mcp`; observed endpoint locators: https://api.latticehq.com/mcp, https://api.latticehq.com/.well-known/oauth-protected-resource/mcp, and https://api-auth.latticehq.com/.well-known/oauth-authorization-server — observed 2026-12-11.
- **S5 — Speakeasy setup canonical section.** Repository doctrine, `doctrine/speakeasy-setup.md` — observed 2026-12-11.
