---
setup_version: 1
---

# Microsoft MCP Server for IT Admins

Use a Microsoft work or school account. An account with the **Cloud Application Administrator** or **Application Administrator** role must register a public client application and approve the delegated permissions before people connect. Each connecting person also needs the Entra roles required by the Microsoft Graph operations they run.

### Register the client application {#register-client-application}

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/CreateApplicationBlade/quickStartType~/null/isMSAApp~/false) and register an application for the Speakeasy AI Control Plane.
2. Under **Supported account types**, select **Accounts in this organizational directory only**.
3. Under **Redirect URI**, select **Public client/native (mobile & desktop)** and enter `{{ gram.oauth.callback_url }}`. Do not register it as a **Web** redirect: Microsoft requires this integration to be a public client.
4. Create the registration, then copy the **Application (client) ID**. You use it when you [connect your Speakeasy credentials](speakeasy.md#connect-speakeasy-credentials).

Do not create a client secret. Each person signs in with their own work account.

<!-- screenshot: Entra app registration showing the public-client redirect URI; IDs redacted -->

### Add Microsoft Graph permissions {#add-graph-permissions}

1. Open the registration's **API permissions** page, then select **Add a permission > Microsoft Graph > Delegated permissions**.
2. Add the required `MCP.Server.Access` and `User.Read` permissions.
3. Choose the additional permissions below for the tasks your team needs, then select **Add permissions**.
4. On **API permissions**, select **Grant admin consent for <tenant>**. Consent at sign-in alone doesn't cover the additional permissions.

**Recommended read-only access**

For a general Entra and Intune inventory, add these ten permissions alongside the two required above. For a narrower setup, choose only the relevant tasks. Each person also needs the corresponding access in Entra or Intune.

- `User.Read.All` — View user profiles and account status.
- `GroupMember.Read.All` — List groups and their members.
- `Device.Read.All` — Check Entra device registrations and join status.
- `Application.Read.All` — Inspect app registrations and enterprise applications.
- `Policy.Read.All` — Review Conditional Access policies.
- `AuditLog.Read.All` — Review sign-ins and directory audit logs.
- `RoleManagement.Read.Directory` — Identify administrators and their role assignments.
- `DeviceManagementManagedDevices.Read.All` — Check Intune device inventory, compliance status, and last sync time.
- `DeviceManagementConfiguration.Read.All` — Review Intune device configurations and compliance policies.
- `DeviceManagementApps.Read.All` — Inspect managed apps and app policies in Intune.

The [Microsoft MCP server](https://learn.microsoft.com/en-us/graph/mcp-server/overview) supports read-only access to Intune and excludes Intune reporting APIs. Granting Intune write permissions won't enable changes through this server.

**Optional Entra changes**

Add only the permissions for changes you want people to make. For example, to manage membership in existing groups, use `GroupMember.ReadWrite.All` rather than granting control over the groups themselves.

- `User.Create` — Create users.
- `User.ReadUpdate.All` — Update user profiles.
- `User.EnableDisableAccount.All` with `User.Read.All` — Enable or disable accounts.
- `GroupMember.ReadWrite.All` with `User.ReadBasic.All` or `User.Read.All` — Add or remove users from groups.
- `Group.ReadWrite.All` — Create, edit, or delete groups.

**Optional security and governance access**

- `IdentityRiskyUser.Read.All` — Identify users flagged as risky.
- `IdentityRiskEvent.Read.All` — Investigate risk detections.
- `LicenseAssignment.Read.All` — Review license assignments.
- `RoleEligibilitySchedule.Read.Directory` with `RoleManagement.Read.Directory` — Check eligibility for privileged roles.
- `AccessReview.Read.All` — Inspect access reviews.

For other tasks, see [Microsoft's sample prompts and required permissions](https://learn.microsoft.com/en-us/graph/mcp-server/mcp-server-sample-prompts).

To restrict the integration to selected people, open its enterprise application, set **Assignment required?** to **Yes**, and assign the approved users or groups.

<!-- screenshot: Entra API permissions showing the MCP and scenario permissions with consent status; tenant details redacted -->
