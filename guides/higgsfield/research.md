---
research_version: 1
slug: higgsfield
researched_at: 2026-12-10T18:31:31Z
---

# Higgsfield — Research Dossier

Status: complete

## Server facts

- Higgsfield publishes a hosted MCP server at `https://mcp.higgsfield.ai/mcp` using Streamable HTTP. The official Higgsfield MCP page links clients to this exact URL.
- The Speakeasy catalogue entry is `ai.higgsfield/mcp`, titled **Higgsfield**, published with the same remote URL.
- An unauthenticated initialize request returns HTTP 401 and points to `https://mcp.higgsfield.ai/.well-known/oauth-protected-resource/mcp`.
- Protected-resource metadata identifies `https://higgsfield.ai/_clerk` as the authorization server and advertises `openid`, `email`, and `offline_access`.
- Authorization-server metadata advertises authorization-code and refresh-token grants, PKCE S256, CIMD, and dynamic client registration. The Speakeasy AI Control Plane can therefore use **Auto-Configure**; the reader does not create or paste a client ID or client secret.
- The provider page presents Higgsfield as a way to generate images, videos, and other creative media from supported AI clients. It does not document a plan gate, administrator approval, or provider-side MCP enablement step.

## Credential flow

- Authentication option `oauth-dynamic` uses OAuth with dynamic client registration.
- `upstream_setup` is `none`: before adding the server, the operator opens no Higgsfield console and creates no credentials.
- Each user needs a Higgsfield account and signs in through Higgsfield's browser flow when first using the server.
- No redirect URI is pasted at Higgsfield. The Control Plane registers its client automatically through the authorization server's advertised CIMD or DCR support.

## Console walkthrough

There is no provider-side console walkthrough. Having a Higgsfield account is a standing prerequisite, not a setup step.

## Speakeasy setup

Canonical source: `doctrine/speakeasy-setup.md`, observed 2026-12-10.

Per-guide values:

- Remote URL: `https://mcp.higgsfield.ai/mcp`.
- Transport: Streamable HTTP.
- Add-server path: catalogue only. The public Speakeasy catalogue snapshot identifies `ai.higgsfield/mcp` as published with the fixed hosted remote.
- Authentication option: OAuth with **User Identity**.
- Discovered identity provider: `https://higgsfield.ai/_clerk`.
- Client registration: automatic. The probe reports CIMD and DCR support, with CIMD preferred when both are advertised.
- Current dashboard flow, checked against AICP `main` at commit `7878cc02134ca3f1bf3fcc7628ef0f39131820e4`: the catalog dialog uses **Add to Project** when Guardrails are unavailable. When Guardrails are offered, it uses **Continue** followed by **Skip**. Success shows **Added to your project > View server**; a disabled installation retains **Finish setup**. Remote server credentials are under **Settings > Sign-in > Credentials**. The operator checks for an existing credential before using **Add credential** with **Each person's own account** and the Higgsfield sign-in detected from the server. Disabled servers are enabled under **General > Availability** by choosing **Enabled**, selecting **Save**, then confirming with **Continue**.
- Credential fields: none. Speakeasy discovers Higgsfield's Authorization Server and registers the Client automatically.
- Fixed anchors carried from doctrine: `{#add-server-in-speakeasy}` and `{#connect-speakeasy-credentials}`.
- Further reading: `https://higgsfield.ai/mcp`.
- First-use outcome: each person signs in with their own Higgsfield account and follows Higgsfield's authorization prompts.

## Research limitations

- Higgsfield's public MCP page documents the remote URL and links directly to a client connection flow, but it does not publish the exact labels shown during Higgsfield sign-in or authorization. The Guide does not name those labels.
- The page documents no plan gate, organization-level MCP control, administrator approval, or role requirement. None is rendered.
- CIMD and DCR were confirmed from live metadata. No registration was attempted because it would create a client at Higgsfield.
- The public page does not document post-authorization data boundaries or account-level permission behavior, so the Guide makes no claim about them.

## Operator decisions

- Use the catalogue-only add path because `ai.higgsfield/mcp` is a published Speakeasy catalogue entry and has one fixed, non-tenanted remote.
- Treat a Higgsfield account as the only documented prerequisite. Do not add claims about subscriptions, credits, workspace roles, or permissions without public evidence.

## Provenance

Source inventory from the sweep:

- **Higgsfield MCP page — `https://higgsfield.ai/mcp`:** primary public MCP page and connection link.
- **Higgsfield site discovery — `https://higgsfield.ai/robots.txt` and `https://higgsfield.ai/sitemap.xml`:** checked for additional MCP setup or administration documentation; no separate setup guide was found.
- **Live MCP and OAuth metadata — `mcp.higgsfield.ai` and `higgsfield.ai/_clerk`:** authentication and registration behavior.
- **Speakeasy catalogue — `ai.higgsfield/mcp`:** publication state, title, transport, and remote URL.
- **Speakeasy setup doctrine — `doctrine/speakeasy-setup.md`:** fixed guide structure and anchors.
- **AICP dashboard source — `speakeasy-api/aicp` `main`:** current catalog installation, credential, and availability labels and transitions.

Sources drawn from:

- `https://higgsfield.ai/mcp` ("Higgsfield MCP | AI Image & Video Generation for Any Agent") — observed `2026-12-10T18:31:31Z`. Backs the provider's MCP offering, the hosted MCP URL in its **Add Higgsfield to Claude** link, and the media-generation description.
- `https://mcp.higgsfield.ai/mcp` — observed `2026-12-10T18:31:31Z`. An unauthenticated initialize request returned HTTP 401 with a `resource_metadata` challenge and scopes `openid email offline_access`.
- `https://mcp.higgsfield.ai/.well-known/oauth-protected-resource/mcp` — observed `2026-12-10T18:31:31Z`. Backs the canonical resource URL, authorization server, scopes, and bearer-header method.
- `https://higgsfield.ai/.well-known/oauth-authorization-server/_clerk` — observed `2026-12-10T18:31:31Z`. Backs the issuer and authorization and token endpoints, authorization-code and refresh-token grants, PKCE S256, CIMD support, and dynamic registration endpoint.
- Speakeasy catalogue entry `ai.higgsfield/mcp` at snapshot `bd85ba749755a081ed57699d0c2e0f5e9fdf8edd` — observed `2026-12-10T18:31:31Z`. Backs the published status, title, fixed Streamable HTTP remote, and DCR support flag.
- `doctrine/speakeasy-setup.md` — observed `2026-12-10T18:31:31Z`. Backs the fixed anchors and closing-pointer form.
- `speakeasy-api/aicp` `client/dashboard` at `main` commit `7878cc02134ca3f1bf3fcc7628ef0f39131820e4` — observed `2026-12-10T18:31:31Z`. Backs the conditional **Add to Project** or **Continue > Skip** flow, **Added to your project**, **View server**, **Finish setup**, **Settings > Sign-in > Credentials**, **Add credential**, **Each person's own account**, detected sign-in, and the **General > Availability** enablement flow.
