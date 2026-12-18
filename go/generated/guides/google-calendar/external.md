---
setup_version: 1
---

# Google Calendar setup

The Calendar MCP server is generally available. Use a Google Cloud project whose administrator can enable services, configure **Google Auth Platform**, and create OAuth credentials. Enabling services requires `serviceusage.services.enable`, normally provided by **Service Usage Admin** or **Owner**. Each connecting user needs access to the calendars and events they will use. If Calendar is **Restricted** or the new app requires approval, you also need a Google Workspace administrator with the **Service Settings** privilege.

Before you begin, have the application or security owner configure prompt and response screening for malicious content or prompt injection. If the organization does not use Google Model Armor, document the alternative screening and the accepted risk.

### Enable the Google Calendar APIs {#enable-google-calendar-apis}

1. Open the [Google Cloud console](https://console.cloud.google.com/) and sign in.
2. In the toolbar resource selector, select the project and keep it selected throughout the Google Cloud steps.
3. Open **APIs & Services** > **API Library**.
4. In **Search for APIs & Services**, search for `Google Calendar API`.
5. Open **Google Calendar API**.
6. Click **Enable**. If the API is already enabled, continue.
7. Reopen **APIs & Services** > **API Library**.
8. In **Search for APIs & Services**, search for `Calendar MCP API`.
9. Open **Calendar MCP API**.
10. Click **Enable**. If the API is already enabled, continue.

<!-- screenshot: Calendar MCP API showing its enabled state -->

### Configure the OAuth consent screen {#configure-oauth-consent}

Obtain approval from the application or security owner before accepting the user data policy.

1. Open **Google Auth Platform** > **Branding**.
2. If you see **Google Auth platform not configured yet**, click **Get Started**. Otherwise, retain the approved **Branding** and **Audience**, then continue at **Data Access** below.
3. Under **App Information**, enter a recognizable app name, such as `Calendar MCP Server`, in **App name**.
4. In **User support email**, choose a monitored address.
5. Click **Next**.
6. Under **Audience**, select **Internal** if every connecting user belongs to the project's organization. Otherwise, select **External**.
7. Click **Next**.
8. Under **Contact Information**, enter a monitored **Email address**.
9. Click **Next**.
10. Under **Finish**, review the Google API Services User Data Policy.
11. With approval, select **I agree to the Google API Services: User Data Policy**.
12. Click **Continue**.
13. Click **Create**.
14. Open **Data Access**.
15. Click **Add or Remove Scopes**.
16. Under **Manually add scopes**, paste these three scope URLs:

    ```
    https://www.googleapis.com/auth/calendar.calendarlist.readonly
    https://www.googleapis.com/auth/calendar.events.freebusy
    https://www.googleapis.com/auth/calendar.events.readonly
    ```

17. Click **Add to Table**.
18. Click **Update**.
19. Click **Save**.

If you selected **External** and the app is in **Testing**, add each connecting account:

1. Open **Audience**.
2. Under **Test users**, click **Add users**.
3. Enter each connecting user's email.
4. Click **Save**.

Each **Testing** authorization expires seven days after consent. When it expires, the user must complete browser authorization again.

<!-- screenshot: Data Access with all three scopes selected -->

### Create the OAuth client {#create-oauth-client}

1. Open **Google Auth Platform** > **Clients**.
2. Click **Create Client**.
3. In **Application type**, select **Web application**.
4. In **Name**, enter a recognizable name such as `Speakeasy AI Control Plane`.
5. Under **Authorized redirect URIs**, click **+ Add URI**.
6. In **URIs**, enter this value:

   ```
   {{ gram.oauth.callback_url }}
   ```

Prepare an approved secret store before the next step. Google shows the client secret after creation and does not make it accessible again.

7. Select **Use this client for an AI-powered agent**.
8. Click **Create**.

This opens **OAuth 2.0 client created**.

<!-- screenshot: Create Client immediately before creation with the callback template populated -->

### Copy the OAuth credentials {#copy-oauth-credentials}

1. In **OAuth 2.0 client created**, copy **Client ID** to the approved credential handoff or password manager.
2. Copy **Client Secret** to the approved secret store before closing the dialog.

Keep both values for [connecting your credentials](speakeasy.md#connect-speakeasy-credentials).

If you close the dialog before storing the secret, return to **Google Auth Platform** > **Clients** and repeat [Create the OAuth client](#create-oauth-client) to create a new web client with the same callback URL. Store and use the new **Client ID** and newly shown **Client Secret**; Google will not make the original secret accessible again. If Workspace app approval is required, approve the new Client ID in the next step.

<!-- screenshot: the client list with identifiers redacted; do not capture the secret-bearing dialog -->

### Permit the OAuth app under Workspace policy if required {#permit-workspace-app}

Before skipping this step, confirm with the Workspace security owner whether Calendar is **Restricted** or the new app requires approval. To complete it, you need the Google Workspace **Service Settings** administrator privilege.

1. Open [admin.google.com](https://admin.google.com/) and sign in to the Google Admin console.
2. Open **Security** > **Access and data control** > **API controls**.
3. Click **Manage App Access**.
4. Under **Configured apps**, click **Configure new app**.
5. Enter the **Client ID** you copied in [Copy the OAuth credentials](#copy-oauth-credentials).
6. Click **Search**.
7. Select the matching OAuth app.
8. Select the organizational units that contain the connecting users.
9. Click **Continue**.
10. Under **Access to Google data**, have the application or security owner choose **Trusted**. Do not choose **Limited** for restricted Calendar access.
11. Click **Continue**.
12. Review the settings.
13. Click **Finish**.

Return to the Speakeasy AI Control Plane.

<!-- screenshot: the review screen with identifiers and user data redacted -->
