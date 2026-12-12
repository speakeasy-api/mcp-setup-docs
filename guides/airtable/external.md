---
setup_version: 1
---

# Prepare Airtable

Each person needs an Airtable account and access to the bases, apps, or workspaces they will connect. Airtable applies that person's existing permissions to every MCP action. If your enterprise organization restricts third-party integrations, you also need an Airtable administrator who can allowlist this integration.

### Confirm each user's Airtable access {#confirm-airtable-access}

Ask each user to sign in to Airtable and confirm that they can open every base or app they need through MCP.

Base permissions determine what the connection can do:

- **Owner**, **Creator**, or **Editor** access can read and update records that the user is permitted to access.
- **Commenter** or **Read-only** access can read, but cannot create or update records.
- Interface-only access exposes only the data and actions available on supported interface pages. It does not provide access to the underlying base.

If a base is missing after sign-in, first ask the user to reconnect and confirm that they selected it during Airtable consent. If the base cannot be selected, ask a base Owner, Creator, or organization administrator to grant the needed base-level or interface access. This is an access issue, not a blocked integration; do not change the organization's third-party integration policy to fix it.

<!-- screenshot: Airtable base or interface access dialog showing the user's permission level; no record data visible -->

### Allow a blocked integration in a restricted organization {#allow-restricted-integration}

Skip this step unless Airtable says the integration is blocked by your organization.

Ask the affected user for the client ID shown with the blocked integration. Then an Airtable super admin, org unit admin, or integration admin with the required Admin Panel access must:

1. Open **Admin Panel**.
2. Go to **Settings > Integrations & development > Third party integration allowlist**.
3. Click **Allow integration**.
4. Enter the client ID supplied by the user.
5. Click **Save**.

Keep the organization-wide restriction enabled. This allowlists the specific integration without weakening the policy for other integrations. If you do not know who manages Airtable, contact your internal IT team; Airtable Support does not identify enterprise account administrators.

<!-- screenshot: Admin Panel > Settings > Integrations & development > Third party integration allowlist, with client ID redacted -->
