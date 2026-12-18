---
setup_version: 1
---

# Set up Google Drive (Speakeasy-hosted)

Use a Google Cloud project where you can enable the Google Drive API, configure the Google Auth platform, and create OAuth credentials. Every person who connects needs a Google account with access to the Drive files they intend to search or read.

Sign in at [console.cloud.google.com](https://console.cloud.google.com) and select the project that will own the API and OAuth client. If your organization restricts Drive scopes or unconfigured apps, arrange access to a Google Workspace **Service Settings administrator** and obtain the application or security owner's approval.

### Enable the Google Drive API {#enable-drive-api}

1. Open the [Google Drive API enablement flow](https://console.cloud.google.com/flows/enableapi?apiid=drive.googleapis.com).
2. Confirm the intended project if prompted.
3. Click **Enable**. If the API is already enabled, continue to the next section.

<!-- screenshot: Google Drive API with Enable, or its enabled state -->

### Configure the OAuth consent screen {#configure-oauth-consent}

Open [Google Auth platform > Branding](https://console.cloud.google.com/auth/branding).

If **Google Auth platform not configured yet** appears:

1. Click **Get Started**.
2. Under **App Information**, enter a recognizable **App name** and choose a **User support email**.
3. Click **Next**.
4. Under **Audience**, choose:
   - **Internal** if only people in the Google Cloud project's organization will connect.
   - **External** if other Google accounts will connect.
5. Click **Next**.
6. Under **Contact Information**, enter an email address Google can use for project notifications.
7. Click **Next**.
8. Review the Google API Services User Data Policy, select **I agree to the Google API Services: User Data Policy**, and click **Continue**.
9. Click **Create**.

For an External app in **Testing**:

1. Open **Audience**.
2. Under **Test users**, click **Add users**.
3. Add every Google account that will test the connection.
4. Click **Save**.

Testing supports at most 100 test users. With this Drive scope, Testing authorizations generally expire after seven days. Before wider External production use, complete any verification and security assessment Google requires for restricted scopes.

Add the read-only Drive scope:

1. Open **Data Access**.
2. Click **Add or Remove Scopes**.
3. Select `https://www.googleapis.com/auth/drive.readonly`. If it is not listed, use **Manually add scopes**.
4. For read-only access, continue with only that scope. If the application and security owners approve write tools, also select:
   - `https://www.googleapis.com/auth/drive.file` to create or copy files. This limits access to files the app creates or that a user shares with the app.
   - `https://www.googleapis.com/auth/drive` to update, share, or trash arbitrary files the person can access. This is a broad, restricted scope.
5. Click **Update**.
6. Click **Save**.

The default `drive.readonly` scope lets the hosted server search and read the files each person can already access; it does not authorize the server's write tools or bypass Drive sharing and Workspace policy.

<!-- screenshot: Data Access with drive.readonly selected and user information excluded -->

### Create the OAuth client {#create-oauth-client}

1. Open [Google Auth platform > Clients](https://console.cloud.google.com/auth/clients).
2. Click **Create Client**.
3. Under **Application type**, choose **Web application**.
4. Enter a recognizable **Name**.
5. Under **Authorized redirect URIs**, click **Add URI**.
6. Enter this redirect URI exactly:

   ```text
   {{ gram.oauth.callback_url }}
   ```

7. Prepare an approved secret store. The next dialog displays the client secret only once.
8. Click **Create**.
9. In **OAuth client created**, copy the client ID and client secret into the approved secret store.

If you miss the one-time secret, return to **Google Auth platform > Clients**, delete the affected OAuth client, and repeat this section with the same callback URL. Use the replacement client ID and client secret.

Google requires the redirect URI in the authorization request to exactly match this value. Changes can take from five minutes to several hours to propagate.

<!-- screenshot: OAuth client created dialog with Client ID and Client secret redacted -->

### Allow the app in Google Workspace when required {#allow-workspace-app}

Skip this section if your Workspace policy already allows the OAuth client and its Drive scope.

A Service Settings administrator configures the app:

1. Sign in at [admin.google.com](https://admin.google.com).
2. Open **Security > Access and data control > API controls**.
3. Click **Manage App Access**.
4. Click **Configure new app**.
5. Enter the client ID from [Create the OAuth client](#create-oauth-client).
6. Click **Search** and select the matching app.
7. Select the organizational units whose users will connect.
8. Click **Continue**.
9. Choose the access approved by the security owner for the read-only Drive scope.
10. Click **Continue**, review the settings, and click **Finish**.

Continue to [Add the server in Speakeasy](speakeasy.md#add-server-in-speakeasy).

<!-- screenshot: Manage App Access review with the client ID redacted -->
