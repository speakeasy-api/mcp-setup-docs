# Postman research dossier

Observed 2026-12-12. This dossier covers the hosted Postman MCP server and does not authorize calls to Postman tools.

## Sources checked

- [About the Postman MCP server](https://learning.postman.com/docs/reference/postman-api/postman-mcp-server/overview/) — official toolset, region, and authentication overview.
- [Set up the Postman remote MCP server](https://learning.postman.com/docs/reference/postman-api/postman-mcp-server/postman-mcp-remote-server/) — official endpoint and client setup instructions.
- Unauthenticated protocol and OAuth discovery requests to the endpoints and metadata URLs recorded in `meta.yaml`. No client was registered and no API key was created or sent.
- Workspace searches found no existing Postman catalogue entry or setup guide. The dashboard already had a regression fixture asserting that distinct Postman region and toolset URLs are retained; it was not an entry or endpoint claim.
- The paired AICP dashboard source and GRW-573 review feedback establish the current chooser, completion, credential reuse, and availability controls described below.

## Established facts

- Postman offers Streamable HTTP remotes in US and EU regions. Minimal is `/minimal`; Full is `/mcp`.
- Minimal is Postman's default and contains essential tools for basic operations. Postman describes it as faster and suitable when only core features are needed. Full exposes all available Postman API tools.
- The US Minimal and Full endpoints both returned `401` with `WWW-Authenticate` pointing to endpoint-specific protected-resource metadata. Both protected-resource documents name `https://mcp.postman.com` as the authorization server.
- Authorization-server metadata reports issuer `https://mcp.postman.com`, authorization-code and refresh-token grants, S256 PKCE, a dynamic registration endpoint, and client ID metadata document support. The catalogue-native discovery command completed for both US endpoints with `authSetup=dcr`, `supportsDcr=true`, and `supportsCimd=true`. The metadata does not advertise a `scopes_supported` list; no scope claim is made.
- Both US choices therefore share one safe per-user OAuth setup. Full can be offered only as an explicit choice; it must not be selected by default because it broadens the available tools.
- Postman documents that OAuth is unavailable for the EU remote. EU Minimal and Full returned `401` without OAuth resource metadata and require a Postman API key in an Authorization bearer header. The current catalogue entry-level authentication metadata cannot safely mix that API-key path with US OAuth, so EU endpoints are not included. Users must not be redirected from EU to US.
- Other Code, Learn, and Context Graph toolsets are outside this issue.
- The official icon sources are Postman's Voyager-hosted `postman-logo-icon-orange.svg` and `postman-logo-orange-stacked.png`. The square SVG mark is used for the catalogue icon; the official PNG is retained as the server icon.

## Installation decisions

- Publish `com.postman/mcp` with US Minimal first and US Full second.
- The endpoint chooser names both the region and toolset, explains the access difference, and preselects only **US · Minimal (recommended)**. Because the chooser permits multiple selections, choosing Full instead requires clearing Minimal before selecting **US · Full**. Automatic installs are limited to Minimal.
- Use automatic per-user OAuth registration for both included remotes. Do not request or store a Postman API key.
- Keep EU as a documented limitation until the install flow can represent region-specific authentication separately.
- Current dashboard flow: when Guardrails are unavailable, installation uses **Add to Project**; when offered, it uses **Continue** followed by **Skip**. Success uses **Added to your project > View server**, while a disabled result offers **Finish setup**. Credentials are under **Settings > Sign-in > Credentials**. Reuse or turn on a matching credential before adding one; when adding, the flow offers **New from existing** or **New from scratch** with DCR. Disabled servers are enabled under **General > Availability** with **Enabled**, **Save**, and **Continue** when prompted.

Screenshot notes: capture the endpoint chooser with Minimal selected and Full unselected, including the separate checkboxes; **Settings > Sign-in > Credentials** with an enabled matching Postman credential; and **Settings > General > Availability** with **Enabled** selected. Redact credential values.

## Human verification status

Not performed by automation. A person must install US Minimal, sign in, confirm the tool list, and reconnect without duplicate client registration. US Full and both EU variants remain unverified. Verification must not invoke tools, send API requests through Postman, or modify collections.
