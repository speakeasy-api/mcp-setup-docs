---
research_version: 1
slug: intercom
researched_at: 2026-12-18T03:32:51Z
---

# Intercom — Research Dossier

Source ruling for this revision: Intercom's public MCP guide is authoritative for regional server URLs, transport, availability, and OAuth support. Live OAuth discovery is authoritative for the current registration method. Both regional endpoints now publish protected-resource metadata that leads to authorization-server metadata with a registration endpoint. `mise run catalogue:discover` reports complete discovery with `authSetup=dcr` and `supportsDcr=true` for both endpoints. The published catalogue entry contains only the US endpoint, so the guide uses the catalogue for US workspaces and **Hosted remotely** for the EU endpoint. Both paths use Dynamic Client Registration (DCR).

## Server facts

- **Remote URLs:**
  - US: `https://mcp.intercom.com/mcp`
  - EU: `https://mcp.eu.intercom.com/mcp`
- **Region selection:** `app.intercom.com` identifies a US-hosted workspace and `app.eu.intercom.com` identifies an EU-hosted workspace.
- **Availability:** Intercom documents the MCP server for US- and EU-hosted workspaces. Australian-hosted workspaces are not supported.
- **Transport:** Streamable HTTP.
- **Authentication:** OAuth 2.0. Both regional authorization servers advertise a dynamic client registration endpoint, authorization code and refresh token grants, and S256 PKCE. Neither advertises CIMD.
- **Protected-resource metadata:** each `/mcp` endpoint returns a Bearer challenge with path-specific metadata that names the matching regional authorization server and the `mcp operator` scopes.

## Credential flow

Speakeasy discovers the regional authorization server from the selected MCP endpoint and dynamically registers an OAuth client. The reader does not create an Intercom Developer Hub app and does not paste a client ID or client secret.

Each person connects their own Intercom account in the browser. On Intercom's MCP consent page, they verify that **Redirects to** belongs to Speakeasy before they continue to Intercom's authorization screen. Their existing workspace access limits the tools and data available through the server; in particular, the authorizing teammate's conversation access limits conversation operations.

## Console walkthrough

### Identify the workspace region {#identify-workspace-region}

- Open the intended Intercom workspace and inspect the hostname.
- Map `app.intercom.com` to the US MCP endpoint.
- Map `app.eu.intercom.com` to the EU MCP endpoint.
- Stop for `app.au.intercom.com`; Intercom does not support Australian-hosted workspaces.
- If the workspace is not found, use **Your account region** on Intercom's sign-in page and sign in again.

## Speakeasy setup

Canonical source: `doctrine/speakeasy-setup.md`, read 2026-12-17.

Per-guide values:

- US add-server path: **From the catalog**. The published Intercom entry contains `https://mcp.intercom.com/mcp`.
- EU add-server path: **Hosted remotely** with `https://mcp.eu.intercom.com/mcp`, which is not in the published catalogue entry.
- Identity: **User Identity** with one credential per person.
- Registration: **Dynamic Client Registration (DCR)**. Discovery is complete for both endpoints; there is no client ID or secret to paste.
- Authorization: each person signs in to the intended Intercom workspace, verifies the **Redirects to** address on Intercom's MCP consent page, and approves access in the browser.
- Further reading: `https://developers.intercom.com/docs/guides/mcp`.

### Add the server in Speakeasy {#add-server-in-speakeasy}

For a US workspace, use **MCP** > **Add new** > **From the catalog**, find Intercom, and add it with **User Identity**. For an EU workspace, choose **Hosted remotely**, enter `https://mcp.eu.intercom.com/mcp`, verify connectivity, select **User identity**, and save.

### Connect your credentials {#connect-speakeasy-credentials}

Reuse an enabled matching Intercom credential when available. Otherwise add an **Each person's own account** credential, keep the discovered Intercom sign-in, and use **Dynamic Client Registration (DCR)**. Enable the server if needed, then connect the intended Intercom account from **Inspect**.

## Open questions

- The discovery probes validate metadata and DCR advertisement, not a full browser authorization or authenticated tool call. Revalidate end to end if Intercom changes its registration policy or redirect handling.
- Intercom's public guide does not name a required plan or administrator role.

## Provenance

Sources drawn from:

- `https://developers.intercom.com/docs/guides/mcp` ("Model Context Protocol (MCP)") — observed `2026-12-18T03:32:51Z`. Backs the US and EU endpoints, Australian exclusion, Streamable HTTP, OAuth and DCR support and the browser consent sequence.
- `https://developers.intercom.com/docs/build-an-integration/getting-started` ("Set up a Workspace") — observed `2026-12-18T03:32:51Z`. Confirms that Developer Hub app creation is the generic integration path; the hosted MCP flow does not require the reader to create an app.
- `https://developers.intercom.com/docs/build-an-integration/learn-more/authentication/oauth-scopes` ("OAuth Scopes") — observed `2026-12-18T03:32:51Z`. Backs scope-based access and the additional limit imposed by the authorizing teammate's conversation access.
- `https://developers.intercom.com/docs/build-an-integration/learn-more/authentication` ("Authentication") — observed `2026-12-18T03:32:51Z`. Confirms OAuth for public integrations and access tokens for private workspace access.
- `https://developers.intercom.com/llms.txt` ("Intercom developer documentation index") — observed `2026-12-18T03:32:51Z`. Was searched to confirm the current integration, authentication, OAuth scope, and MCP documentation set.
- `https://www.intercom.com/help/en/articles/6124430-regional-data-hosting` ("Regional Data Hosting") — observed `2026-12-18T03:32:51Z`. Backs workspace-host mapping, wrong-region sign-in recovery, the regional MCP endpoints, and the Australian exclusion.
- `https://app.intercom.com/admins/sign_in` — observed `2026-12-18T03:32:51Z`. Backs the current region-selector labels.
- `https://mcp.intercom.com/mcp` and `https://mcp.eu.intercom.com/mcp`, their path-specific protected-resource metadata, and their authorization-server metadata — observed `2026-12-18T03:32:51Z`. Both probes completed with DCR advertised and no CIMD support.
- `doctrine/speakeasy-setup.md` — observed `2026-12-18T03:32:51Z`. Backs the canonical Speakeasy flow and labels.
