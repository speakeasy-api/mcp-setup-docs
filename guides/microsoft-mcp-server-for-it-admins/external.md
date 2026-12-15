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
3. In the same Microsoft Graph delegated-permissions list, add only the permissions required for the IT scenarios you intend to expose. Examples include `User.Read.All`, `Group.ReadWrite.All`, `Policy.Read.All`, and `DeviceManagementManagedDevices.Read.All`.
4. Select **Grant admin consent for <tenant>** for `MCP.Server.Access` and every other permission that requires administrator consent.

Do not add the scenario permissions to the MCP client's OAuth scope value. Microsoft MCP Server uses the Graph permissions approved on the app registration.

To restrict the integration to selected people, open its enterprise application, set **Assignment required?** to **Yes**, and assign the approved users or groups.

<!-- screenshot: Entra API permissions showing the MCP and scenario permissions with consent status; tenant details redacted -->
