---
provider: Airtable
slug: airtable
observed_at: 2026-12-12T05:55:06Z
---

# Airtable — Research Dossier

## Source ruling

Airtable's Help Center article, developer MCP documentation, and live OAuth metadata are authoritative. The Help Center page supplied in GRW-571 was publicly readable on 2026-12-12. It was updated two days before observation and supplies the current permission, troubleshooting, and enterprise allowlist guidance. The developer page supplies the hosted URL and OAuth authorization flow. The live endpoint probe supplies discovery and registration facts. Speakeasy dashboard labels and generic recovery behavior come from `doctrine/speakeasy-setup.md` at its cited product-source revision. Current catalogue, paired-wizard, credential, availability, and success-path labels were confirmed in GRW-571 review against the paired AICP implementation on 2026-12-12.

No icon is added by this guide: the guide schema has no icon field, and no catalogue icon or private catalogue content was copied. The Control Plane catalogue controls any icon shown for a catalogue entry.

## Server facts

- Airtable hosts one shared streamable-HTTP remote at `https://mcp.airtable.com/mcp`. [Airtable MCP server overview and setup, Authentication and configuration; observed 2026-12-12]
- The remote requires OAuth for the documented end-user path. Airtable recommends OAuth for end-user connections and supports Dynamic Client Registration (DCR). [Airtable MCP server overview and setup, Authentication; observed 2026-12-12]
- Probe result: the MCP endpoint returned `401` with protected-resource metadata at `https://mcp.airtable.com/.well-known/oauth-protected-resource`. The metadata names issuer `https://airtable.com/oauth2/v1`. Its authorization-server metadata publishes authorization endpoint `https://airtable.com/oauth2/v1/authorize`, token endpoint `https://airtable.com/oauth2/v1/token`, S256 PKCE, CIMD support, and DCR endpoint `https://airtable.com/oauth2/v1/register`. Both CIMD and DCR are advertised; Airtable's troubleshooting page specifically says to select DCR when a CIMD request fails with `invalid client_id or mismatched redirect_uri`. [endpoint probe; observed 2026-12-12; Using the Airtable MCP server, Troubleshooting MCP connection problems]
- Use DCR for a new per-person credential in the Control Plane. No client secret or callback registration is required from the operator for this path. [endpoint probe; GRW-571 paired-dashboard review; observed 2026-12-12]

## Credential flow

OAuth is user delegated. After installation, each person opens Airtable in a browser, signs in, and authorizes the connection. During authorization, that person chooses exactly which bases, apps, and workspaces to connect. They can later add or remove resources at the Airtable third-party integrations page, also reachable from the Airtable user profile through **Integrations > Third-party integrations**. [Airtable MCP server overview and setup, Authentication; Using the Airtable MCP server, Managing your MCP integration; observed 2026-12-12]

Consent does not enlarge access. The server mirrors each person's existing Airtable permissions:

- Owner, Creator, or Editor permissions can set up OAuth integrations and manage MCP access, and can read or update records they are permitted to access.
- Workspace owners or creators can create bases in that workspace; base-level Creator permission alone cannot create a new base.
- Commenter or Read-only access allows reading only.
- Interface-only access remains limited to data and actions exposed by supported interface pages and their settings. It is not base access.

[Using the Airtable MCP server, Plan availability and Permissions; Allowing AI to act on behalf of users with interface-only access; FAQs; observed 2026-12-12]

The current credential recovery path is **Settings > Sign-in > Credentials**. Keep a matching enabled Airtable credential or re-enable it. If none exists, use **Add credential > Each person’s own account > New from scratch > Dynamic Client Registration (DCR)**, or reuse a compatible existing registration. Airtable documents that CIMD can be rejected, so new registrations use DCR. [GRW-571 paired-dashboard review; Using the Airtable MCP server, Authorization fails with invalid client_id or mismatched redirect_uri; observed 2026-12-12]

## Provider preparation

### Confirm Airtable access {#confirm-airtable-access}

Every user needs an Airtable account and access to at least one base, app, or workspace they intend to select during consent. The permission level on that resource determines what MCP can do. If a wanted base is missing after sign-in, first repeat consent and confirm it was selected. Only when the base cannot be selected should the user ask a base Owner, Creator, or organization administrator for base-level or interface access. Having Editor access only to an interface is separate and may expose only an **Interface only** option. [Using the Airtable MCP server, MCP prerequisites; Managing your MCP integration; I have Editor permissions but can only create an Interface only token; GRW-571 review; observed 2026-12-12]

This missing-resource case differs from an organization blocking the integration: a blocked integration prevents OAuth connection and calls for allowlisting the client; missing base access calls for access to that base and does not call for changing organization integration policy. [Using the Airtable MCP server, Your admin hasn't allowlisted the integration; I have Editor permissions but can only create an Interface only token; observed 2026-12-12]

### Allow the integration in a restricted organization {#allow-restricted-integration}

This step is conditional. If an enterprise organization restricts third-party integrations and the authorization says the integration is blocked, an Airtable super admin, org unit admin, or integration admin with the necessary Admin Panel access must allowlist this integration. In **Admin Panel > Settings > Integrations & development > Third party integration allowlist**, click **Allow integration**, enter the client ID supplied by the affected user, and click **Save**. This procedure preserves the organization-wide restriction while allowing the specific integration. [Using the Airtable MCP server, How can admins enable a blocked MCP integration? and Who at my organization can enable third-party integrations or MCP?; observed 2026-12-12]

Airtable Support will not identify an enterprise account's administrators. Users should contact their internal IT team or the group that manages Airtable. [Using the Airtable MCP server, Who at my organization can enable third-party integrations or MCP?; observed 2026-12-12]

## Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

In **MCP Gateway > MCP**, use **Add new**. With **User identity**, the Airtable catalogue entry opens **Setup** directly. Its wizard includes **Setup plan**, **Allow the integration**, and **Connect and test**; it exposes the DCR **Client ID**, covers per-user Airtable consent, and provides **Sign in** and **Test connection** actions. If **Guardrails** appears, use **Continue**, then **Skip**. The generic success path is **Added to your project > View server**. The **Hosted remotely** path uses `https://mcp.airtable.com/mcp`, **Verify connectivity**, **User identity**, and **Save** and has no **User session issuer** field. `speakeasy_add_server: auto` preserves the catalogue-with-hosted-fallback behavior. [GRW-571 paired-dashboard and wizard review; doctrine/speakeasy-setup.md, Add the MCP Server; observed 2026-12-12]

### Connect your credentials {#connect-speakeasy-credentials}

For recovery, open **Settings > Sign-in > Credentials**. Keep or enable the matching credential; otherwise add one through **Add credential > Each person’s own account > New from scratch > Dynamic Client Registration (DCR)**, or reuse a compatible existing registration. Availability is under **Settings > General**: select **Enabled**, select **Save and Continue** if prompted, then return to **Setup**. [endpoint probe; GRW-571 paired-dashboard review; observed 2026-12-12]

At first use, each person completes Airtable sign-in and consent and chooses resources. If the client says **authentication required** and lists no tools, run the client's login/connect action and finish authorization in the browser. If sign-in or consent was interrupted or later disconnected, reconnect the integration; Airtable's disconnected OAuth troubleshooting page says the user may need to reauthorize, and the Control Plane connection should be retried. A blocked-integration message instead goes to the allowlist procedure. For a missing base, first repeat consent and verify it was selected; ask an owner for access only when it cannot be selected. [Using the Airtable MCP server, Troubleshooting MCP connection problems and Managing your MCP integration; Troubleshooting disconnected OAuth integrations in Airtable; GRW-571 review; observed 2026-12-12]

## Setup-affecting constraints

- Existing Airtable permissions are the ceiling; OAuth consent cannot grant additional record, schema, workspace, or interface permissions. [Using the Airtable MCP server, Permissions and Limitations and dependencies]
- Users can revoke the connection or remove individual bases under **user profile > Integrations > Third-party integrations**. [Using the Airtable MCP server, FAQs]
- Some interface layouts are unsupported. A failed request may be reported as no matching records; a supported grid or list page, or base-level read access, is required instead. [Using the Airtable MCP server, Limitations and dependencies]
- Development bases for managed apps return a 403; installed child or production bases can be called. [Using the Airtable MCP server, FAQs]

All facts above were observed 2026-12-12 from the cited sections.

## Research limitations

- Public Airtable documentation does not expose the Control Plane catalogue, so catalogue presence and catalogue icon could not be independently verified. The setup guide provides the hosted fallback and does not claim a catalogue entry is present.
- Browser consent was not completed because that requires a human Airtable account and may require an enterprise administrator. Exact consent-button text is therefore not claimed.
- The dashboard was not browser-tested with a live Airtable account in this session. Current labels and flow were verified from the paired wizard implementation and GRW-571 review; browser consent still requires a human Airtable account.

## Operator decisions

- Use the shared hosted endpoint, dynamic OAuth, and **User identity**.
- Keep or enable a matching credential; otherwise add a per-person DCR credential or reuse a compatible existing registration.
- Keep enterprise third-party restrictions in place and allowlist only this client when required.

## Provenance

### Source inventory

1. Airtable Help Center, [Using the Airtable MCP server](https://support.airtable.com/articles/9897799762-using-the-airtable-mcp-server), official, observed 2026-12-12. Publicly readable; establishes permissions, resource management, troubleshooting, and admin allowlisting.
2. Airtable Developers, [MCP server overview and setup](https://airtable.com/developers/agents/mcp/getting-started), official, observed 2026-12-12. Establishes endpoint, OAuth recommendation, DCR, and resource selection during consent.
3. Airtable Help Center, [Troubleshooting disconnected OAuth integrations in Airtable](https://support.airtable.com/articles/6412360049-Troubleshooting-disconnected-OAuth-integrations-in-Airtable), official, observed 2026-12-12. Establishes reconnection and reauthorization recovery.
4. Live OAuth endpoint probe of `https://mcp.airtable.com/mcp`, official endpoint observation, observed 2026-12-12. Establishes PRM, issuer, endpoints, PKCE, CIMD, and DCR discovery.
5. `doctrine/speakeasy-setup.md`, observed 2026-12-12. Establishes baseline Control Plane labels and catalogue/fallback patterns.
6. GRW-571 paired-dashboard and wizard review, observed 2026-12-12. Establishes the current Setup routing, wizard steps, generic success path, credential recovery, availability controls, hosted-remote fields, and missing-base recovery. No private URL or customer data was supplied or used.

### Source records

The structured source records are in `meta.yaml`. Section-level citations above bind each setup-affecting fact to a public document or doctrine locator and observation date.
