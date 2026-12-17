---
status: complete
last_verified: 2026-12-15
---

# Microsoft MCP Server for IT Admins — Research Dossier

## Server facts

- Microsoft documents the shared streamable HTTP endpoint as `https://mcp.svc.cloud.microsoft/admin`.
- The server exposes Microsoft Graph tools for IT administration, including users, groups, devices, applications, and policies. The permissions available to a person remain bounded by their delegated Microsoft Graph permissions and tenant role.
- The server is for Microsoft work or school accounts. Microsoft's setup requires a single-tenant Entra app registration when a client does not support Client ID Metadata Documents (CIMD). Registration and administrator consent require the Cloud Application Administrator or Application Administrator role; each user also needs the Entra roles required by the Graph operations they run.
- An unauthenticated initialize request returned `401` with a `resource_metadata` challenge. The protected-resource document names `https://login.microsoftonline.com/organizations/v2.0` as the authorization server and lists the two required scopes.

## Credential flow

Use delegated OAuth with a manually registered public client application. Register the Speakeasy callback as a **Mobile and desktop applications** redirect URI. Do not create a client secret. Microsoft says web clients such as ChatGPT still use a public client registration and leave the secret empty.

The client requests exactly these server scopes:

```text
https://mcp.svc.cloud.microsoft/admin/MCP.Server.Access https://mcp.svc.cloud.microsoft/admin/User.Read
```

`MCP.Server.Access` requires administrator consent. Add the delegated Microsoft Graph permissions needed for the intended IT scenarios to the app registration and grant administrator consent where required. Do not append those scenario permissions to the MCP client's scope value: the MCP server uses the permissions consented on the app registration.

The server supports CIMD, but the Microsoft client table does not establish CIMD support for the Speakeasy AI Control Plane. Use Microsoft's documented preregistered client ID path. OAuth discovery is partial in the catalogue probe, so the catalogue entry must omit `supportsDcr`, `supportsCimd`, `authSetup`, and `authDiscoveryStatus`.

## Console walkthrough

### Register the client application {#register-client-application}

In the Microsoft Entra admin center, register a new application with **Accounts in this organizational directory only**. Add `{{ gram.oauth.callback_url }}` under **Mobile and desktop applications**, not **Web**, so Entra treats it as a public client. Record the **Application (client) ID**.

### Add Microsoft Graph permissions {#add-graph-permissions}

Under **API permissions > Add a permission > Microsoft Graph > Delegated permissions**, add the required `MCP.Server.Access` and `User.Read` permissions plus the Graph permissions required for the intended scenarios, such as `User.Read.All`, `Group.ReadWrite.All`, `Policy.Read.All`, or `DeviceManagementManagedDevices.Read.All`. Grant administrator consent for `MCP.Server.Access` and every other permission that requires it.

Optionally set **Assignment required?** to **Yes** on the enterprise application and assign only the approved users or groups.

## Speakeasy setup

Canonical source: `doctrine/speakeasy-setup.md`, checked against the Speakeasy dashboard source on 2026-12-15.

Per-guide values:

- Add-server path: custom remote. The embedded catalogue entry remains unpublished because its default Add flow cannot configure the required manually registered Microsoft client before reporting success.
- Identity: **User identity**.
- Remote URL: `https://mcp.svc.cloud.microsoft/admin`.
- Registration method: manual, with the public client's Application (client) ID and no client secret.
- Authorization server: `https://login.microsoftonline.com/organizations/v2.0` from protected-resource metadata.
- Authorization endpoint: `https://login.microsoftonline.com/organizations/oauth2/v2.0/authorize`.
- Token endpoint: `https://login.microsoftonline.com/organizations/oauth2/v2.0/token`.
- Scopes: `https://mcp.svc.cloud.microsoft/admin/MCP.Server.Access https://mcp.svc.cloud.microsoft/admin/User.Read`.
- If a token endpoint authentication method is shown, Microsoft documents `client_secret_post` for clients that require the control even though this is a public client; leave the client secret empty.
- Further reading: `https://learn.microsoft.com/en-us/graph/mcp-server/get-started`.

Rendered canonical flow:

1. In **MCP Gateway > MCP**, use **Add new > Hosted remotely**, paste `https://mcp.svc.cloud.microsoft/admin` into **MCP server URL**, and select **Verify connectivity** if prompted.
2. Select **User identity**, then select **Save**. The server can remain disabled while identity setup is incomplete.
3. In **Settings > Sign-in > Credentials**, keep or turn on a matching enabled Microsoft organizational credential. If none exists, use **Add credential > Each person's own account > New from scratch**.
4. Confirm the documented organizational authorization server and endpoints, enter the registered public client ID, leave the secret empty, enter the two required server scopes, and use `client_secret_post` if the token authentication control appears. Confirm the callback is `{{ gram.oauth.callback_url }}` and add the credential.
5. If needed, use **Settings > General > Availability**, choose **Enabled**, select **Save**, and confirm with **Continue**. Each person signs in with their own work account on first use.

The setup guide must retain the canonical anchors `add-server-in-speakeasy` and `connect-speakeasy-credentials`, include the redacted screenshot placeholders, and close with the Microsoft MCP documentation link.

## Research limitations

The endpoint and metadata were probed without credentials; no tenant application was registered and no authenticated tool call was made. The current Microsoft client compatibility table does not list the Speakeasy AI Control Plane. Write actions require MCP elicitation and Microsoft's latest supported protocol version; read tools can work on earlier protocol versions, but write support through Speakeasy was not verified.

## Operator decisions

The catalogue name is `com.microsoft/mcp`, following the vendor-domain naming rule. The entry remains unpublished because the default catalogue Add flow cannot configure the required manually registered Microsoft client before reporting success, so the guide uses the custom remote path. The setup guide uses manual client registration because catalogue discovery was partial and Speakeasy is not documented as a CIMD client by Microsoft.

## Provenance

- Microsoft, [Get started with Microsoft MCP Server for IT Admins](https://learn.microsoft.com/en-us/graph/mcp-server/get-started), page metadata dated 2026-12-09; observed 2026-12-15.
- Microsoft, [Microsoft MCP Server for IT Admins overview](https://learn.microsoft.com/en-us/graph/mcp-server/overview); observed 2026-12-15.
- Microsoft protected-resource metadata, [`https://mcp.svc.cloud.microsoft/.well-known/oauth-protected-resource/admin`](https://mcp.svc.cloud.microsoft/.well-known/oauth-protected-resource/admin); observed 2026-12-15.
- Microsoft identity platform, [`organizations` OpenID configuration](https://login.microsoftonline.com/organizations/v2.0/.well-known/openid-configuration); observed 2026-12-15.
- `doctrine/speakeasy-setup.md`; observed 2026-12-15.
- Speakeasy dashboard source under `client/dashboard`; observed 2026-12-15.
