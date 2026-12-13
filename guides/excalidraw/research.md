---
research_version: 1
slug: excalidraw
researched_at: 2026-12-12T05:55:10Z
---

# Excalidraw — Research Dossier

## Server facts

- **Remote URL:** `https://mcp.excalidraw.com/mcp`.
- **Purpose:** Excalidraw's hosted MCP App creates hand-drawn diagrams and can return an interactive Excalidraw interface to clients that support MCP Apps. [Excalidraw MCP App README][readme]
- **Transport:** Streamable HTTP. Excalidraw's deployment redirects `/` to `/mcp`, rewrites `/mcp` to the server implementation, and the implementation uses `StreamableHTTPServerTransport` in stateless mode. [Hosted routing][routing] · [Streamable HTTP implementation][implementation]
- **Authentication observation:** direct `initialize` and `tools/list` requests to `https://mcp.excalidraw.com/mcp` without credentials each returned HTTP 200 as `text/event-stream`. Initialization negotiated protocol `2025-06-18` and identified `Excalidraw` version `1.0.0`. No authentication challenge was returned. This verifies unauthenticated initialization and tool listing; no tool execution was attempted.
- **Canonical endpoint choice:** the README publishes `https://mcp.excalidraw.com`; the deployment redirects that root to `/mcp`. The catalogue and guide use the resolved endpoint once, `https://mcp.excalidraw.com/mcp`, rather than creating duplicate entries. [Excalidraw MCP App README][readme] · [Hosted routing][routing]
- **Provider setup:** none documented for the hosted endpoint. The README directs clients to add the remote URL and does not describe account enrollment, credentials, sign-in, or a paid-plan requirement. Its self-deployment instructions also state that no environment variables are needed. [Excalidraw MCP App README][readme]
- **Interactive rendering:** the README says the app works with clients that support MCP Apps. This establishes a client capability requirement, not that the Speakeasy dashboard or gateway renders MCP Apps. Interactive rendering through Speakeasy remains unverified. [Excalidraw MCP App README][readme]

## Credential flow

There is no documented credential flow for this hosted endpoint, and direct initialization and tool listing succeeded without credentials. The Speakeasy AI Control Plane needs no API key, token, OAuth client, callback URL, or upstream header for that verified flow. `{{ gram.oauth.callback_url }}` is not used.

Gateway access and upstream authentication are separate: a project still controls access to its Speakeasy MCP Gateway, while the upstream Excalidraw server itself accepts MCP initialization and tool listing without credentials.

## Console walkthrough

Excalidraw requires no provider console, sign-in, app registration, credential creation, or upstream authorization before adding the hosted server.

### Confirm the hosted Excalidraw server {#confirm-hosted-excalidraw-server}

- Use the fixed remote URL `https://mcp.excalidraw.com/mcp`.
- Do not add a second entry for `https://mcp.excalidraw.com`; it redirects to the same deployment.
- Values entered or copied during External setup: none.
- Transition: proceed directly to adding **Excalidraw** from the Speakeasy MCP Catalog.
- Screenshot exception: there is no provider console or meaningful visual state for this public-URL confirmation.

## Speakeasy setup

Use the catalogue path selected by `speakeasy_add_server: catalog`:

### Add the server in Speakeasy {#add-server-in-speakeasy}

Follow `doctrine/speakeasy-setup.md` with **Excalidraw**, the catalogue path, and **No Identity**. Add no upstream headers. The catalogue entry is the standard path; the fixed hosted URL above is the source endpoint and can be used by clients that require a custom remote configuration.

### Connect your credentials {#connect-speakeasy-credentials}

There are no upstream credentials. Keep **No Identity** selected. Project members still use the project's normal MCP Gateway access controls to connect their clients.

## Verification and safety boundary

On 2026-12-12, the unauthenticated smoke test:

1. sent MCP `initialize` to `https://mcp.excalidraw.com/mcp` and received HTTP 200;
2. sent `tools/list` and received HTTP 200 with five tools: `read_me`, `create_view`, `export_to_excalidraw`, `save_checkpoint`, and `read_checkpoint`;
3. invoked no tools and did not create, upload, export, or share a drawing.

This verifies that the upstream is reachable without credentials and lists tools over Streamable HTTP. It does not verify MCP Apps rendering in any Speakeasy surface.

## Research limitations

- No interactive MCP App was rendered because the acceptance boundary permits initialization and tool listing only.
- No authenticated provider or Speakeasy dashboard session was used. Dashboard rendering and the end-to-end project Add interaction remain unverified.
- Public no-auth guides are supported by the guide schema through an open credential option, so no fallback to a credential workflow or invented sign-in step is needed.

## Sources

- [Excalidraw MCP App README][readme] — observed 2026-12-12. Official remote URL, MCP Apps requirement, purpose, and no-environment-variable deployment statement.
- [Hosted routing][routing] — observed 2026-12-12. Official redirect from `/` to `/mcp` and rewrite to the hosted MCP implementation.
- [Streamable HTTP implementation][implementation] — observed 2026-12-12. Official stateless Streamable HTTP transport and `/mcp` route.
- `https://mcp.excalidraw.com/mcp` — observed 2026-12-12. Direct unauthenticated `initialize` and `tools/list` responses; no upstream tool was invoked.
- `doctrine/speakeasy-setup.md` — observed 2026-12-12. Canonical catalogue Add flow and current Speakeasy labels.

[readme]: https://github.com/excalidraw/excalidraw-mcp/blob/main/README.md
[routing]: https://github.com/excalidraw/excalidraw-mcp/blob/main/vercel.json
[implementation]: https://github.com/excalidraw/excalidraw-mcp/blob/main/src/main.ts
