---
research_version: 1
slug: elevenlabs
researched_at: 2026-12-16T01:20:22Z
---

# ElevenLabs — Research Dossier

## Server facts

- ElevenLabs provides a hosted remote MCP server at `https://api.elevenlabs.io/v1/mcp`, with nothing to install locally. The official local `elevenlabs-mcp` repository is deprecated in favor of this hosted server. [ElevenLabs MCP server][mcp-overview] · [Official local-server repository][local-repository]
- The full endpoint exposes ElevenAgents management and ElevenCreative tools. ElevenLabs separately publishes `https://api.elevenlabs.io/v1/mcp-creative` for customers who only need creative tools and says customers do not need both because the full endpoint already includes every creative tool. This guide and catalogue entry use the full endpoint. [Hosted MCP server][hosted-mcp] · [ElevenCreative MCP][creative-mcp]
- The global endpoint is `https://api.elevenlabs.io/v1/mcp`. Enterprise isolated environments use `https://api.eu.residency.elevenlabs.io/v1/mcp`, `https://api.in.residency.elevenlabs.io/v1/mcp`, or `https://api.sg.residency.elevenlabs.io/v1/mcp`. Isolated environments have separate accounts and workspaces. [Hosted MCP server, Data residency regions][hosted-mcp] · [Data residency][data-residency]
- ElevenLabs does not document a minimum paid plan or separate entitlement for the global hosted endpoint. It requires an ElevenLabs account, workspace access, and OAuth authorization. Data residency is an Enterprise feature. [ElevenLabs MCP server][mcp-overview] · [Data residency][data-residency]
- Generations use the selected workspace's credits. Reading the tool list or listing agents does not perform a generation; use those actions to verify setup without generating audio or spending ElevenLabs generation credits. [ElevenLabs MCP server, Creative tools][mcp-overview] · [Hosted MCP server, Example prompts][hosted-mcp]
- The endpoint uses MCP over HTTPS with Streamable HTTP behavior. Live unauthenticated initialization probes returned OAuth challenges, and `mise run catalogue:discover` completed for all four endpoints. [Global endpoint][global-endpoint] · [EU endpoint][eu-endpoint] · [India endpoint][india-endpoint] · [Singapore endpoint][singapore-endpoint]
- ElevenLabs' ability to connect external MCP servers to ElevenAgents is a separate feature in the opposite connection direction and is not required for this hosted endpoint. [External MCP integration][external-mcp]

## Credential flow

Authentication uses OAuth. No ElevenLabs API key is copied into the client. Each person signs in with an account for the selected environment, chooses a workspace, reviews the requested permissions, and selects **Authorize**. Access is limited by the approved OAuth permissions and that person's workspace role. [ElevenLabs MCP server][mcp-overview] · [Hosted MCP server][hosted-mcp]

OAuth discovery was probed for all four endpoints on 2026-12-16:

- Each endpoint returned a 401 challenge with protected-resource metadata.
- The global resource names `https://api.us.elevenlabs.io` as its issuer. Each isolated resource names its matching regional API host.
- Every authorization server advertises authorization-code and refresh-token grants, S256 PKCE, and Client ID Metadata Documents (CIMD). None advertises a Dynamic Client Registration endpoint.
- Protected-resource metadata advertises these scopes: `convai_read`, `convai_write`, `text_to_speech`, `speech_history_read`, `flows`, `image_video_generation`, `voice_generation`, `ads_read`, `ads_write`, `user_read`, `pronunciation_dictionaries_read`, `pronunciation_dictionaries_write`, and `webhooks_write`. Speakeasy does not require the operator to enter them; ElevenLabs presents the requested permissions during consent.
- ElevenLabs states that no client registration is needed for clients that support hosted client metadata. The catalogue discovery result was `authSetup=cimd`, `supportsCimd=true`, and `authDiscoveryStatus=complete` for every endpoint.

No provider-side credential or application registration is required. The Metadata uses `client_registration: dynamic` because schema version 1 has no CIMD enum; the Dossier and catalogue entry retain the exact CIMD finding.

## Console walkthrough

There is no provider-console preparation. Before adding the server, determine whether the organization uses the global environment or an Enterprise isolated environment. Use the global endpoint unless the organization already has an isolated EU, India, or Singapore workspace. Isolated workspaces use accounts for that environment rather than an `elevenlabs.io` account. [Hosted MCP server, Data residency regions][hosted-mcp]

After Speakeasy configures User Identity, each person signs in through the ElevenLabs OAuth page, selects their workspace, reviews permissions, and selects **Authorize**. [Hosted MCP server, Sign in and authorize][hosted-mcp]

## Speakeasy setup

The paired catalogue work for GRW-595 provides one ElevenLabs entry with the global endpoint and three Enterprise isolated endpoints. Set `speakeasy_add_server: catalog` and select exactly one endpoint for the organization's environment. The Authentication Option is per-user OAuth using CIMD, so choose **User identity**. No external credential fields or manually entered scopes are required.

### Add the server in Speakeasy {#add-server-in-speakeasy}

Open **MCP Gateway > MCP**, select **Add new**, and choose **From the catalog**. On **MCP Catalog**, search for ElevenLabs, open the entry, and select **Add**. Under **Select endpoints to include**, select only the global endpoint or the one Enterprise isolated endpoint matching the organization's workspace, then select **Continue**. Under **Identity**, select **User identity**. Select **Add to Project**; if the button says **Continue**, select it and then select **Skip** on **Guardrails**. If the server remains disabled, select **Finish setup**. Otherwise, after **Added to your project**, select **View server**. Capture the catalogue entry with only the matching endpoint selected and **User identity** chosen.

### Connect your credentials {#connect-speakeasy-credentials}

The add flow normally discovers ElevenLabs and creates a CIMD credential automatically. For recovery, open **Settings > Sign-in > Credentials**. Match the authorization server to the selected endpoint: `https://api.us.elevenlabs.io` for global, or the matching `api.<region>.residency.elevenlabs.io` host for an isolated environment. Keep an enabled matching credential or select **Turn on** for a disabled match. If none exists, select **Add credential > Each person's own account > New from scratch**, confirm the matching authorization server, choose **Client ID Metadata Document (CIMD)**, and select **Add credential**. No API key, client ID, client secret, callback URL, or manually entered scope is required.

If the server is disabled after its credential is configured, open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted. Each person signs in with the account for the selected environment, chooses a workspace, reviews the requested permissions, and selects **Authorize** when first prompted. Capture **Sign-in > Credentials** showing the enabled CIMD credential and matching issuer; redact account and workspace information.

### Verify the connection {#verify-connection}

Open the server's **Inspect** tab. If **Sign in to see this server's tools** appears, select **Connect account** and complete ElevenLabs sign-in. Confirm that the **Tools** list appears. The dashboard loads it with `tools/list`, which verifies protocol connectivity and authorization without invoking a generation tool. Avoid speech, image, video, music, voice-preview, Flow-run, and other generation tools because ElevenLabs documents that generations spend workspace credits. Capture **Inspect** showing the tool list with account and workspace information redacted. [Speakeasy dashboard source][speakeasy-dashboard]

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [ElevenLabs' MCP documentation][mcp-overview].

This transclusion follows [the canonical setup doctrine](../../doctrine/speakeasy-setup.md). The OAuth client supports ElevenLabs' authorization-code flow, refresh tokens, S256 PKCE, and CIMD according to [the OAuth capability reference](../../doctrine/ai-control-plane-oauth.md).

## Research limitations and open questions

- OAuth sign-in was not completed because no ElevenLabs account was available. The sign-in, workspace selection, consent action, and permission behavior come from ElevenLabs' public documentation.
- CIMD registration was not exercised because doing so requires a real client metadata document and user authorization. Public authorization-server metadata advertises CIMD, and all four endpoint probes completed successfully.
- ElevenLabs does not state a minimum plan for connecting to the global endpoint. This guide does not infer one. The documented Enterprise requirement applies only to isolated data-residency environments.
- The published documentation does not name the hosted endpoint's transport as “Streamable HTTP.” The classification comes from the official endpoints' POST-only MCP protocol behavior and successful platform discovery, not from the separate external-MCP integration page.
- The paired catalogue entry is not yet merged. This guide must merge first, followed by the catalogue change, so the guide URL exists when the entry becomes available.

## Provenance

All sources were observed on 2026-12-16.

- [ElevenLabs MCP server][mcp-overview] — official provider documentation; hosted endpoint, OAuth, no API keys, workspace selection, permissions, full server scope, and generation credit behavior.
- [Hosted MCP server][hosted-mcp] — official provider documentation; global and isolated endpoints, CIMD setup, OAuth actions, agent capabilities, example read-only prompt, and separation from external MCP integration.
- [ElevenCreative MCP][creative-mcp] — official provider documentation; creative-only endpoint, overlap with the full endpoint, and generation credit behavior.
- [Data residency][data-residency] — official provider documentation; Enterprise plan requirement for isolated environments.
- [Official local-server repository][local-repository] — official provider repository; local server deprecation and hosted replacement.
- [External MCP integration][external-mcp] — official provider documentation; establishes that attaching external MCP servers to ElevenAgents is a separate feature.
- [Global endpoint][global-endpoint], [EU endpoint][eu-endpoint], [India endpoint][india-endpoint], and [Singapore endpoint][singapore-endpoint] — live endpoint observations; Streamable HTTP behavior and OAuth challenges.
- [Global authorization-server metadata][global-auth], [EU authorization-server metadata][eu-auth], [India authorization-server metadata][india-auth], and [Singapore authorization-server metadata][singapore-auth] — live endpoint observations; issuers, OAuth endpoints, grants, S256 PKCE, and CIMD support.
- [Speakeasy dashboard source][speakeasy-dashboard] — official product source; **Inspect**, **Connect account**, and **Tools** labels, and tool-list loading behavior.
- GRW-595 operator context — paired catalogue-entry and credit-free verification requirements; no private catalogue content copied.
- [Speakeasy setup doctrine](../../doctrine/speakeasy-setup.md) — catalogue, identity, availability, and screenshot controls.
- [Speakeasy OAuth capability reference](../../doctrine/ai-control-plane-oauth.md) — supported client flow, PKCE, refresh, discovery, and CIMD.

[mcp-overview]: https://elevenlabs.io/docs/eleven-api/resources/mcp-server
[hosted-mcp]: https://elevenlabs.io/docs/eleven-agents/operate/hosted-mcp
[creative-mcp]: https://elevenlabs.io/docs/eleven-creative/mcp
[data-residency]: https://elevenlabs.io/docs/overview/administration/data-residency
[local-repository]: https://github.com/elevenlabs/elevenlabs-mcp
[external-mcp]: https://elevenlabs.io/docs/eleven-agents/customization/tools/mcp
[global-endpoint]: https://api.elevenlabs.io/v1/mcp
[eu-endpoint]: https://api.eu.residency.elevenlabs.io/v1/mcp
[india-endpoint]: https://api.in.residency.elevenlabs.io/v1/mcp
[singapore-endpoint]: https://api.sg.residency.elevenlabs.io/v1/mcp
[global-auth]: https://api.us.elevenlabs.io/.well-known/oauth-authorization-server
[eu-auth]: https://api.eu.residency.elevenlabs.io/.well-known/oauth-authorization-server
[india-auth]: https://api.in.residency.elevenlabs.io/.well-known/oauth-authorization-server
[singapore-auth]: https://api.sg.residency.elevenlabs.io/.well-known/oauth-authorization-server
[speakeasy-dashboard]: https://github.com/speakeasy-api/gram/tree/c03dc45ad4/client/dashboard/src/pages/mcp/x/tabs
