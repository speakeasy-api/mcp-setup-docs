---
setup_version: 1
---

# Speakeasy-hosted Gmail setup

You need a Google Cloud project where you can enable the Gmail API and configure Google Auth Platform. Each person who connects needs a Google account with access to the intended Gmail mailbox. Prepare secure storage for the OAuth client secret. Sign in at [console.cloud.google.com](https://console.cloud.google.com/) and select the intended project in the resource selector.

### Enable the Gmail API {#enable-gmail-api}

1. Open **APIs & Services** > **API Library**.
2. Confirm that the intended project is selected in the resource selector.
3. In **Search for APIs & Services**, enter `Gmail API`.
4. Select **Gmail API**.
5. Click **Enable**.

<!-- screenshot: the Gmail API detail page with the selected project visible and Enable ready to click -->

### Configure the OAuth consent screen {#configure-oauth-consent}

1. Open **Google Auth Platform** > **Branding**.
2. If **Google Auth Platform not configured yet** appears, click **Get Started**.
3. Under **App Information**, enter an organization-approved **App name**, such as `Speakeasy-hosted Gmail`.
4. In **User support email**, choose your email address or an appropriate Google group.
5. Click **Next**.
6. Under **Audience**, choose **Internal** if only people in your Google Workspace organization will connect. Otherwise, choose **External**.
7. Click **Next**.
8. Under **Contact Information**, enter an **Email address** for project notifications.
9. Click **Next**.
10. Under **Finish**, review the Google API Services User Data Policy.
11. If you accept the policy, select **I agree to the Google API Services: User Data Policy**.
12. Click **Continue**, then click **Create**.
13. If you selected **External**, open **Audience**.
14. Under **Test users**, click **Add users**.
15. Enter the email addresses that will authorize the first connections, then click **Save**.
16. Open **Data Access**.
17. Click **Add or Remove Scopes**.
18. Under **Manually add scopes**, paste these scopes:

    ```text
    https://www.googleapis.com/auth/gmail.readonly
    https://www.googleapis.com/auth/gmail.modify
    https://www.googleapis.com/auth/gmail.compose
    https://www.googleapis.com/auth/gmail.send
    https://www.googleapis.com/auth/gmail.settings.basic
    ```

19. Click **Add to Table**.
20. Click **Update** to return to **Data Access**.
21. Click **Save**.

Google classifies the Gmail read and modify scopes as restricted. If an external app will move beyond testing, Google can require verification and a restricted-scope assessment. Check your organization's Google approval process before adding more users.

If Google Auth Platform is already configured, keep your organization's approved branding and audience. Add test users when applicable, then use **Data Access** to add the five scopes.

<!-- screenshot: Data Access showing the five Gmail scopes, with user email addresses excluded -->

### Create the OAuth client {#create-oauth-client}

1. From Google Auth Platform, open **Clients**.
2. Click **Create Client**.
3. Set **Application type** to **Web application**.
4. Enter an organization-approved **Name**, such as `Speakeasy-hosted Gmail`.
5. Under **Authorized redirect URIs**, click **+ Add URI**.
6. Enter the callback below. On Speakeasy's default domain, it resolves to `https://ai.speakeasy.com/mcp/remote_login_callback`. If your organization serves MCP servers from a custom domain, register the callback shown in the Authorization Server sheet in Speakeasy instead.

    ```text
    {{ gram.oauth.callback_url }}
    ```

7. Select **Use this client for an AI-powered agent**.
8. Prepare to save the secret in your approved secret manager. Google shows or permits downloading the full client secret only when it is created.
9. Click **Create**.
10. Copy the **Client ID** for [Connect your credentials](speakeasy.md#connect-speakeasy-credentials).
11. Copy the **Client Secret** for [Connect your credentials](speakeasy.md#connect-speakeasy-credentials), save it in the approved secret manager, and then close the creation result.

If the full secret was not saved:

1. Reopen **Google Auth Platform** > **Clients**.
2. Select the client you created.
3. Under **Client secrets**, disable and delete the missed secret.
4. Click **Add Secret**.
5. Immediately save the replacement in secure storage and use that value in Speakeasy.

<!-- screenshot: the client form showing Web application, the Authorized redirect URIs row, and Use this client for an AI-powered agent, with organization-specific values redacted -->

### Permit the app under Workspace policy {#permit-workspace-app}

Skip this step only after your Google Workspace security owner confirms that Gmail is not **Restricted** for third-party apps.

1. In the [Google Admin console](https://admin.google.com/), open **Security** > **Access and data control** > **API controls** > **Manage App Access**.
2. Under **Configured apps**, click **Configure new app**.
3. Search for the **Client ID** from [Create the OAuth client](#create-oauth-client), then select the matching app.
4. Choose the organizational units that contain the people who will connect.
5. Set **Access to Google data** to **Trusted**.
6. Click **Finish**.

<!-- screenshot: Manage App Access showing the matching OAuth client as Trusted, with organization-specific values redacted -->
