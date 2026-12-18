---
setup_version: 1
---

# Set up Google for Speakeasy-hosted Google Sheets

This guide configures the Google OAuth client for Speakeasy's hosted Google Sheets catalogue server. You need a Google Cloud project where you can enable an API, configure Google Auth platform, and create OAuth credentials. Each person who connects needs a Google account with access to the spreadsheets they intend to use.

Sign in to [console.cloud.google.com](https://console.cloud.google.com). Use the project selector in the toolbar to select the project that will own this integration.

### Enable the Google Sheets API {#enable-google-sheets-api}

1. Open **APIs & Services** > **Library**.
2. Search for `Google Sheets API`.
3. Open **Google Sheets API**.
4. Select **Enable**. If the page shows **Manage**, the API is already enabled.

<!-- screenshot: Google Sheets API page with Enable visible; no project identifiers -->

### Configure the OAuth consent screen {#configure-oauth-consent}

Before continuing, confirm that you selected the correct project.

Open **Google Auth platform** > **Branding**. If Google Auth platform is already configured, confirm that its **Audience** includes every person who needs to connect. Retain the approved **Branding** and **Audience** settings, then continue to **Data Access** below. If the audience excludes anyone who needs access, use the project selector to choose a suitable project and repeat [Enable the Google Sheets API](#enable-google-sheets-api) there before continuing.

If **Google Auth platform not configured yet** appears:

1. Select **Get Started**.
2. Under **App Information**, enter a recognizable **App name**, such as `Google Sheets via Speakeasy`.
3. In **User support email**, select a monitored address. Obtain the correct value from the application or security owner if needed.
4. Select **Next**.
5. Under **Audience**, select **Internal** if every connecting person belongs to the project's Google Workspace organization. Otherwise, select **External**.
6. Select **Next**.
7. Under **Contact Information**, enter a monitored **Email address**.
8. Select **Next**.
9. Under **Finish**, review the Google API Services User Data Policy with the application or security owner.
10. If the owner approves the policy, select **I agree to the Google API Services: User Data Policy**.
11. Select **Continue**.
12. Select **Create**.

Next, add the Google Sheets scope:

1. Open **Data Access**.
2. Select **Add or Remove Scopes**.
3. Under **Manually add scopes**, enter this scope:

    ```
    https://www.googleapis.com/auth/spreadsheets
    ```

4. Select **Add to Table**.
5. Select **Update**.
6. Select **Save**.
7. If you selected an **External** audience in **Testing**, open **Audience**.
8. Under **Test users**, select **Add users**.
9. Enter each connecting person's Google Account email address.
10. Select **Save**.

An **External** audience in **Testing** supports up to 100 test users. Google requires each person to authorize the application again after seven days while it remains in testing.

<!-- screenshot: Data Access with the Google Sheets scope selected -->

### Create the OAuth client {#create-oauth-client}

1. Open **Google Auth platform** > **Clients**.
2. Select **Create client**.
3. In **Application type**, select **Web application**.
4. In **Name**, enter a recognizable name, such as `Speakeasy AI Control Plane`.
5. Under **Authorized redirect URIs**, select **+ Add URI**.
6. In **URIs**, enter this value:

   ```
   {{ gram.oauth.callback_url }}
   ```

7. Select **Use this client for an AI-powered agent** when that option appears.

Before you select **Create**, prepare an approved secret store. The next dialog displays the client secret.

8. Select **Create**.

This opens **OAuth 2.0 client created**.

<!-- screenshot: Create client with Web application and the callback template under Authorized redirect URIs -->

### Copy the OAuth credentials {#copy-oauth-credentials}

1. In **OAuth 2.0 client created**, copy the **Client ID** to your approved secret store.
2. Under **Client secrets**, copy the **Client secret** to the same store.

If the dialog closes before you copy the secret and Google no longer shows it:

1. Return to **Google Auth platform** > **Clients**.
2. Select the OAuth client you created.
3. On the client details page, under **Client secrets**, select **Add Secret**.
4. Copy the new secret to your approved secret store when it appears.

Google allows at most two client secrets. If **Add Secret** is unavailable because two secrets already exist, disable and delete an unused secret before creating the replacement.

Keep both values available, then [add the server in the Speakeasy AI Control Plane](speakeasy.md#add-server-in-speakeasy).

<!-- screenshot-exception: do not capture a dialog containing a client secret -->
