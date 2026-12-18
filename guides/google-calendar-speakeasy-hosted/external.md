---
setup_version: 1
---

# Set up Google Calendar (Speakeasy-hosted)

Use a Google Cloud project where you can enable the Google Calendar API, configure the Google Auth platform, and create OAuth credentials. Every person who connects needs a Google account with access to the calendars and events they intend to use.

Sign in at [console.cloud.google.com](https://console.cloud.google.com) and select the project that will own the API and OAuth client. If your organization restricts Calendar scopes or unconfigured apps, arrange access to a Google Workspace **Service Settings administrator** and obtain the application or security owner's approval.

### Enable the Google Calendar API {#enable-calendar-api}

1. Open the [Google Calendar API enablement flow](https://console.cloud.google.com/flows/enableapi?apiid=calendar.googleapis.com).
2. Confirm the intended project if prompted.
3. Click **Enable**. If the API is already enabled, continue to the next section.

<!-- screenshot: Google Calendar API with Enable, or its enabled state -->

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

Testing supports at most 100 test users. Because these Calendar scopes access user data, Testing authorizations generally expire after seven days. Before wider External production use, complete any verification Google requires.

Add the Calendar scopes used for events, availability, and time zone settings:

1. Open **Data Access**.
2. Click **Add or Remove Scopes**.
3. Under **Manually add scopes**, paste these four scope URLs:

   ```text
   https://www.googleapis.com/auth/calendar.calendarlist.readonly
   https://www.googleapis.com/auth/calendar.freebusy
   https://www.googleapis.com/auth/calendar.events.readonly
   https://www.googleapis.com/auth/calendar.settings.readonly
   ```

4. Click **Add to Table**.
5. Click **Update**.
6. Click **Save**.

These scopes let the hosted server list calendars, read events, check availability, and read the person's Calendar time zone. They do not permit changing events or bypass Calendar sharing and Workspace policy.

<!-- screenshot: Data Access with the four Calendar scopes selected and user information excluded -->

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
8. Select **Use this client for an AI-powered agent**.
9. Click **Create**.
10. In **OAuth client created**, copy the client ID and client secret into the approved secret store.

If the dialog closes before you copy the secret, open **Google Auth platform > Clients**, select the client, click **Add Secret**, and copy the new secret to the approved secret store.

Google requires the redirect URI in the authorization request to exactly match this value. Changes can take from five minutes to several hours to propagate.

<!-- screenshot-exception: do not capture a dialog containing a client secret -->

### Allow the app in Google Workspace when required {#allow-workspace-app}

Skip this section if your Workspace policy already allows the OAuth client and its Calendar scopes.

A Service Settings administrator configures the app:

1. Sign in at [admin.google.com](https://admin.google.com).
2. Open **Security > Access and data control > API controls**.
3. Click **Manage App Access**.
4. Click **Configure new app**.
5. Enter the client ID from [Create the OAuth client](#create-oauth-client).
6. Click **Search** and select the matching app.
7. Select the organizational units whose users will connect.
8. Click **Continue**.
9. Under **Access to Google data**, choose **Specific Google data**.
10. Allow only these Calendar and Google Sign-In scopes:

    ```text
    openid
    https://www.googleapis.com/auth/userinfo.email
    https://www.googleapis.com/auth/userinfo.profile
    https://www.googleapis.com/auth/calendar.calendarlist.readonly
    https://www.googleapis.com/auth/calendar.freebusy
    https://www.googleapis.com/auth/calendar.events.readonly
    https://www.googleapis.com/auth/calendar.settings.readonly
    ```

11. Click **Continue**, review the settings, and click **Finish**.

Continue to [Add the server in Speakeasy](speakeasy.md#add-server-in-speakeasy).

<!-- screenshot: Manage App Access review with the client ID redacted -->
