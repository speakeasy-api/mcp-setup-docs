---
research_version: 1
slug: fathom
researched_at: 2026-12-10T18:35:22Z
---

# Fathom — Research Dossier

## Server facts

- Remote URL: `https://api.fathom.ai/mcp`.
- Transport: Streamable HTTP. Fathom describes this as a hosted MCP server that
  can be connected to any MCP-compatible tool with the shared server URL.
- Authentication option documented by this Guide: OAuth with Dynamic Client
  Registration (DCR). The remote's RFC 9728 protected-resource metadata names
  `https://api.fathom.ai` as its authorization server. Its authorization-server
  metadata publishes authorization, token, and registration endpoints; supports
  authorization-code and refresh-token grants with S256 PKCE; and advertises the
  `mcp` scope. It does not advertise CIMD.
- The remote is a shared public URL, not a region-, instance-, or
  organization-specific URL.
- MCP is available to Fathom 3.0+ users. Premium users, paid Team-plan users, and users in an active trial have ongoing MCP access. On the free plan, the first five users to connect from a business-email domain have ongoing access; additional users from that domain receive a 30-day trial. Free users with a personal email address receive a 30-day trial. A user whose trial ends must upgrade to Premium or a paid Team plan to continue. Fathom calls the ongoing entitlement “unlimited MCP access,” but clarifies that this does not mean unlimited request volume; Fathom or the AI assistant may still apply usage or rate limits.
- The MCP connection can access only meetings that the connected user already has permission to view in Fathom; it does not grant access to new categories of data.
- The user authorizes access to meeting data by signing in to Fathom when the
  client asks them to connect. Fathom's documentation does not require a
  provider-side application, client credential, API key, callback registration,
  or other setup for an MCP-compatible tool.

## Credential flow

No provider-side client ID, client secret, API key, callback registration, or
issuer value must be collected for the selected path.

The Speakeasy AI Control Plane can discover OAuth from the remote:

1. An unauthenticated request to the remote returns a `WWW-Authenticate`
   challenge whose `resource_metadata` value is
   `https://api.fathom.ai/.well-known/oauth-protected-resource/mcp`.
2. That document identifies `https://api.fathom.ai` as the authorization server
   and advertises the `mcp` scope.
3. `https://api.fathom.ai/.well-known/oauth-authorization-server` publishes
   `https://api.fathom.ai/mcp/oauth/register` as its DCR endpoint. It supports
   authorization-code and refresh-token grants, public clients, and S256 PKCE.
4. The Speakeasy AI Control Plane registers and retains the resulting OAuth
   client details through **Auto-Configure**. There is no client ID or secret for
   the administrator to paste.
5. When a person first uses the server, they complete Fathom's on-screen sign-in
   and authorization prompts. The connected account determines which meeting
   data is available.

The OAuth client supports the provider requirements observed here: issuer
metadata discovery, DCR, authorization code, refresh tokens, S256 PKCE, and a
public client using token endpoint authentication method `none`.

## Console walkthrough

Fathom documents no provider-side console walkthrough for connecting an
MCP-compatible tool. The reader needs an MCP-eligible Fathom 3.0+ account with permission to view the
meeting data that they intend to access. After the server is configured in the Speakeasy AI
Control Plane, each person signs in to Fathom and completes the provider's
on-screen authorization prompts when first asked.

There are no provider-side step anchors in `external.md` because this selected
DCR path requires no provider configuration.

## Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select
**MCP**, then select **Add new** to open **Add MCP server**. Choose **From the
catalog**. On the **MCP Catalog** page, find Fathom using **Search MCP
servers...**, open its catalog entry, and select **Add**. In **Add to Project**,
keep **User Identity**, then select **Add to Project**. If the button instead
says **Continue**, select it, then select **Skip** on the **Guardrails** step to
finish the install without adding a policy.

A completed install shows **Added to your project** and **View server**. Open
**View server**. If identity setup did not complete, the server remains disabled
and the result instead offers **Finish setup**.

Speakeasy discovers Fathom's authorization server and dynamically registers a
client during installation. There is no **Client ID** or secret to paste.

Screenshot note: the Fathom catalog entry with the **Identity** choice.

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings**, then open **Sign-in > Credentials**. Confirm that
an **Each person's own account** credential exists. Installation normally adds
it automatically. If it is missing, select **Add credential**, choose **Each
person's own account**, and complete the guided credential setup for the
detected Fathom authorization server.

If the server is disabled, open **Settings > General > Availability**, select
**Enabled**, select **Save**, then select **Continue** in the confirmation.

When provider access is first needed, complete Fathom's on-screen browser
sign-in and authorization prompts with the account whose meeting data should be
available.

Screenshot note: **Settings > Sign-in > Credentials** with the Fathom
credential; values redacted.

The closing pointer is: This guide covers setup only. For anything beyond it —
tool behavior, access, limits — see Fathom's MCP documentation at
https://developers.fathom.ai/mcp-docs.

## Open questions

- Fathom's public documentation does not publish the exact labels or content of
  the browser sign-in and authorization prompts. The Setup Guide directs the
  reader to complete Fathom's on-screen prompts without inventing labels.
- The browser authorization was not completed end to end because that requires
  authorizing a Fathom account. Public OAuth discovery confirms the path through
  registration, and Fathom directs other MCP-compatible tools to use the shared
  URL and then authenticate.

## Provenance

### Source inventory

- Developer documentation: `https://developers.fathom.ai`; its index is
  available at `https://developers.fathom.ai/llms.txt`. Used.
- Product and admin surface: `https://fathom.video`; authenticated account and
  authorization UI not probed because setup requires a Fathom account. Public
  OAuth metadata was probed.
- Help center: `https://help.fathom.video`. Used for MCP eligibility, plan
  access, and the connected user's data-access boundary.

### Source records

- `https://help.fathom.video/en/articles/14649409` — observed
  `2026-12-10T18:40:32Z`; Fathom 3.0+ requirement, plan and trial eligibility,
  upgrade requirement after a trial, absence of an API-key requirement, and
  the distinction between ongoing access and request-volume limits.
- `https://help.fathom.video/en/articles/11497793` — observed
  `2026-12-10T18:40:32Z`; the connected user's existing meeting permissions
  bound MCP data access.
- `https://developers.fathom.ai/mcp-docs` — observed
  `2026-12-10T18:35:22Z`; official MCP overview, shared remote URL, support for
  other MCP-compatible tools, and browser authentication requirement.
- `https://developers.fathom.ai/mcp-docs/claude` — observed
  `2026-12-10T18:35:22Z`; direct use of the shared remote URL and authorization
  prompts in a supported client.
- `https://api.fathom.ai/mcp` — observed `2026-12-10T18:36:11Z`; live HTTP 401
  response and RFC 9728 `WWW-Authenticate` challenge.
- `https://api.fathom.ai/.well-known/oauth-protected-resource/mcp` — observed
  `2026-12-10T18:36:11Z`; resource identifier, authorization server, and `mcp`
  scope.
- `https://api.fathom.ai/.well-known/oauth-authorization-server` — observed
  `2026-12-10T18:36:11Z`; issuer, OAuth endpoints, DCR endpoint, absence of
  CIMD, grants, public-client token authentication, PKCE method, and scope.
- `https://github.com/speakeasy-api/aicp/blob/bd85ba749755a081ed57699d0c2e0f5e9fdf8edd/server/internal/mcpregistry/catalogue/entries/ai.fathom/mcp/versions/1.0.0.json`
  — observed `2026-12-10T18:35:22Z`; Fathom catalog identity, title, remote URL,
  transport, and DCR support.
- Speakeasy AI Control Plane `main` at `7878cc02134ca3f1bf3fcc7628ef0f39131820e4` — observed `2026-12-12`; current catalog install completion, optional Guardrails step, credential location and fallback, and availability controls. Source: `client/dashboard/src/pages/catalog/AddServerDialog.tsx`, `client/dashboard/src/pages/catalog/CatalogGuardrailsPhase.tsx`, `client/dashboard/src/components/detail/settings-groups.ts`, `client/dashboard/src/pages/mcp/x/tabs/settings/SettingsTab.tsx`, `client/dashboard/src/pages/mcp/x/tabs/settings/sections/authentication/CredentialsSection.tsx`, and `client/dashboard/src/pages/mcp/x/tabs/settings/sections/VisibilitySection.tsx`.
