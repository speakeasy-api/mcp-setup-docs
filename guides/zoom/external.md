---
setup_version: 1
---

# Set up Zoom

Sign in to [Zoom App Marketplace](https://marketplace.zoom.us/) with an account
that can create apps. If your Zoom account requires app pre-approval, ask an
account administrator to approve the app before users connect.

### Create a General App {#create-general-app}

1. Select **Developers** in the lower-left corner to open **Created Apps**.
2. On **Created Apps**, select the blue plus sign next to **Developer**, then
   select **Build an app**.
3. Select **General app**, then select **Create**.
4. On **Basic Info**, select the edit icon beside the generated app name and
   enter a recognizable name, such as `Speakeasy AI Control Plane`.
5. Under **Select how the app is managed**, select **User-managed**.

<!-- screenshot: Zoom App Marketplace General app creation page with Create visible, followed by Basic Info with User-managed selected -->

### Configure OAuth {#configure-oauth}

On **Basic Info**, find **OAuth Information**.

1. In **OAuth redirect URL**, enter:

   ```
   {{ gram.oauth.callback_url }}
   ```

2. Enable **Use Strict Mode URL**.
3. Under **OAuth allow lists**, add the same complete callback URL.

<!-- screenshot: Basic Info > OAuth Information with OAuth redirect URL, Use Strict Mode URL, and OAuth allow lists visible; exclude credential values -->

### Add Zoom MCP scopes {#add-zoom-mcp-scopes}

1. Open **Scopes**.
2. Select **Add Scopes**.
3. In the scope picker, locate and check each scope under its product:
   - **Meetings:** `meeting:read:search` and `meeting:read:assets`
   - **AI Companion:** `agentic_search:read:search`
   - **Cloud Recording:** `cloud_recording:read:list_user_recordings` and `cloud_recording:read:content`
   - **Docs:** `docs:write:import` and `docs:read:export`
   - **Hub:** `hub:write:content` and `hub:read:content`
4. Select **Done**.
5. In **Scope Description**, explain that the app uses these permissions to
   connect its users to Zoom's hosted MCP server.

An unpublished beta app can be used only by members of the developer's Zoom
account. Follow Zoom's publication flow if people on other Zoom accounts must
authorize the app.

To test the unpublished app, use its development credentials during the
[Speakeasy setup](speakeasy.md), then start the Zoom connection from Speakeasy.
Do not start the test from Zoom's **Local Test** page because that flow does not
originate the required sign-in state in Speakeasy.

<!-- screenshot: the General App Scopes page with Add Scopes and the nine Zoom MCP scopes selected -->

### Copy the client credentials {#copy-client-credentials}

1. Return to **Basic Info** and find **App Credentials**.
2. Copy the **Client ID** for the app environment you will use into your approved
   password manager.
3. Copy its **Client Secret** into your approved password manager.

Use development credentials while testing the app. Use production credentials
only after the app is ready for its published Marketplace environment.

Do not paste the client secret into chat, email, tickets, or source control.

<!-- screenshot: Basic Info > App Credentials with Client ID and Client Secret labels; values excluded or redacted -->
