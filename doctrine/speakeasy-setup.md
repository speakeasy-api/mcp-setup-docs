# Speakeasy setup — canonical file

The single source for every Guide's `speakeasy.md`: the steps a reader
follows in the Speakeasy AI Control Plane after finishing External setup
(`external.md`). This file is doctrine — maintained by a human, read-only
to pipeline agents (constitution I7), changed only per invariant I8.
Technical Research transcludes the skeleton below into each guide's
Research Dossier and records the per-guide values it renders with; the
Writer renders `speakeasy.md` from the Dossier like any other facts.
Consumers may omit this file when Speakeasy setup is already in context
(for example an installed MCP server's detail page showing only
`external.md`).

Dashboard labels and flows checked against `speakeasy-api/aicp` main
`47051c969bc874b43e70533dad6353f7ea5b4437` on 2026-12-12. Under
`client/dashboard/src`, see `pages/catalog/{AddServerDialog,CatalogGuardrailsPhase}.tsx`,
`pages/sources/remote-mcp/CreateRemoteMcp.tsx`,
`lib/authorization-servers/components/IdentityModeCards.tsx`,
`components/detail/settings-groups.ts` and `pages/mcp/x/tabs/settings/`
(`SettingsTab`, `CredentialsSection`, `AddCredentialSheet`, `VisibilitySection`).
Labels are code-level strings; a rendered-UI spot check is still worthwhile.
Controls depend on configuration state and write permission. No role may
invent a label this file does not carry.

## Per-guide values (recorded in the Dossier's Speakeasy setup section)

- `<remote URL>` — from `meta.yaml` `remotes`. The Control Plane
  proxies remote servers over streamable-http. Mark each remote
  `tenanted: true` when the reader must paste a region, instance, or
  org-specific URL rather than a single shared public endpoint. When the
  URL is shared but the guide must still skip the catalog (unreliable
  mapping, multi-endpoint selection), set guide-level
  `speakeasy_add_server: custom-remote` instead of mislabeling remotes
  as tenanted.
- Optional `speakeasy_add_server`: `auto` (default), `catalog`, or
  `custom-remote`.
- The Authentication Option the guide documents, which External-setup
  step produced each credential field, and — for OAuth options — the
  scopes the provider app is configured for. At creation, map per-user
  OAuth to **User identity**, a shared token to **Shared credential**,
  and no managed identity to **Manual**.
- For every OAuth option, record: the probe outcome of the remote URL
  (401 with a `resource_metadata` challenge, 401 without one, or 200
  unauthenticated); the issuer the protected-resource metadata (PRM)
  names; whether that issuer advertises CIMD
  (`client_id_metadata_document_supported`) or a `registration_endpoint`;
  and, when discovery is unavailable, the documented **Issuer URL**,
  authorization and token endpoints. Do not assume the remote MCP URL is the OAuth
  issuer. Missing provider-specific issuer/endpoint evidence is an open
  question, not a value the Writer may invent.
- Record the supported registration method (CIMD, DCR or manual), verified
  issuer, required client fields and exact scopes. Distinguish advertised
  support from verified success. Cite existing evidence for successful
  registration or mark it unverified. Never register a test client to
  probe support. Do not assume blank scopes are safe.
- `<further-reading URL>` — the provider's primary MCP documentation
  page, for the closing pointer.

## Add-server path selection

There are two add-server paths. Pick **exactly one** when the path is
resolved; keep both only when Pulse presence is unresolved **and** no
override applies.

1. **Tenanted** — any `remotes[].tenanted: true` → **Custom remote only**
   (treat as non-registry), even if Pulse lists the provider.
2. Else **`speakeasy_add_server`**:
   - `custom-remote` → Custom remote only
   - `catalog` → catalog only
   - `auto` / omitted → Pulse catalog presence in operator notes:
     - **present** → catalog (**From the catalog**) only
     - **absent** → Custom remote only
     - **ambiguous** / **skipped** / no lookup → both bullets + soft
       catalog-presence open question

Do not keep the alternate path or a catalog-presence open question when
the path is resolved (tenanted, `speakeasy_add_server` override, present,
or absent).

## The skeleton (anchors are fixed; carry them verbatim)

Both path bullets below are **source material**. Research emits only the
matching imperative path (or both when unresolved). Writer renders what
the Dossier chose — not the conditional "If … is in the catalog" framing
when presence is known.

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select
**MCP**, then click **Add new** to open **Add MCP server**.

**Catalog:** Choose **From the catalog**. Search for <Provider> on
**MCP Catalog**, open the entry and select **Add**. If **Select endpoints
to include** appears, specify which endpoints to check and which to clear
for the documented toolset, then select **Continue**. Supply any required
upstream headers and choose the identity below if offered. Select **Add to
Project**. If the button says **Continue** instead, select it, then select
**Skip** on **Guardrails** to proceed without adding a guardrail.

Describe the outcome the reader sees, not a sequence of all three:

- If **Setup** opens automatically, follow the provider's verified setup
  steps there. Do not send the reader back to the install dialog.
- If the server was added but kept disabled pending identity setup, select
  **Finish setup** to open Settings.
- After **Added to your project**, select **View server**.

**Custom remote:** Choose **Hosted remotely**. On **New remote MCP server**,
paste `<remote URL>` into **MCP server URL**. Select **Verify connectivity**
if prompted, choose the identity below and select **Save**. The server's
**Overview** normally opens. If identity setup is incomplete, the server
stays disabled and **Settings** opens instead. Do not append the catalog
endpoint chooser, Guardrails step or completion buttons to this path.

When unresolved, render both paths conditionally using the same steps.
Otherwise render only the selected path.

Under **Identity**, select **User identity** for per-user OAuth. If
automatic setup cannot complete, explain that the server may remain
disabled until credentials are configured. For a shared key, select
**Shared credential** and use **Static credential** with the documented
format, prefix and values from External setup. Select **Manual** only for
no managed identity, not manual OAuth registration. Never ignore an
authentication challenge.

<!-- screenshot: Add MCP server choices, or the provider's catalog entry with the Identity choice -->

### Connect your credentials {#connect-speakeasy-credentials}

For a verified anonymous server, keep this heading and state that no
credential is needed. Omit the credential steps below and replace their
screenshot note with `<!-- screenshot-exception: No credential to configure. -->`.

For a server that needs credentials, explain what setup already configured.
If setup succeeded, do not ask the reader to enter the same values again.
For recovery, open **Settings > Sign-in > Credentials**. Match the server,
issuer and registration method where applicable. Keep an enabled match or
use **Turn on** for a disabled match. Only select **Add credential** if a
new credential is needed. Render only the applicable path and link each
required value to External setup.

For per-user OAuth choose **Each person's own account**. Use **New from
scratch** for a new app or **New from existing** only to copy a verified
matching sign-in. Confirm the authorization server against the documented
issuer. Describe the supported registration method, client ID, required
secret, callback `{{ gram.oauth.callback_url }}` and scopes from the
Dossier. If discovery fails, verify the custom authorization server steps
against the current dashboard before documenting them. Flag missing
evidence rather than guessing.

For a shared token choose **Static credential**. Under **Headers sent to
the server**, specify the documented header and value, including any
required prefix exactly once. Select **Add credential** to finish. Adding
a credential does not grant access by itself.

If the server is disabled and setup is complete, open **Settings > General >
Availability**, choose **Enabled**, select **Save**, then **Continue** if
prompted. For per-user OAuth, each person signs in when first prompted.

<!-- screenshot: Sign-in > Credentials showing the configured credential, values redacted -->

## The closing pointer

The guide's final line — plain prose after the last Speakeasy step in
`speakeasy.md`:

> This guide covers setup only. For anything beyond it — billing, tool
> behavior, limits — see [<Provider>'s MCP documentation](<further-reading URL>).

Rendered as a normal sentence, not a blockquote; the quote above is
template text.

## Review check (not guide text)

Walk each selected path independently from **Add new** to the server page.
Check that each button is visible in the state the preceding step leaves
behind. In particular, distinguish the endpoint chooser's **Continue**
from the one that opens **Guardrails**. Check the success and recovery
paths separately: no duplicate credentials, no catalog actions after a
hosted save, and no instruction to enable a server before setup is complete.

## Out of scope (operator note)

The server's Settings also carry the hosted **Server URL**, publishing,
and plugin surfaces (the dashboard's readiness checklist runs Server URL
→ Authentication → Source → Included in Plugin). Guides stop after
credentials; extend this file deliberately if distribution steps should
ever join guide scope.
