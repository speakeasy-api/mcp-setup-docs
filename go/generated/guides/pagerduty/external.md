---
setup_version: 1
---

# PagerDuty

Use a PagerDuty account with a base role of Manager, Global Admin, or Account
Owner to register the app. Each person who connects also needs a valid
PagerDuty account with permission to use the incidents, services, schedules,
and other resources their tools will access. This catalogue entry connects to
PagerDuty's default US service region.

### Register the PagerDuty app {#register-pagerduty-app}

1. Sign in to your PagerDuty customer account.
2. Select **Integrations**.
3. Select **Developer Tools**, then **App Registration**, to open **My Apps**.
4. Select **New App**.
5. Enter a name and brief description for the Speakeasy connection.
6. Complete the **New App** wizard as prompted.
7. Open the resulting app from **My Apps**.

<!-- screenshot: My Apps with New App and the new app entry; organization-specific information redacted -->

### Configure OAuth {#configure-oauth}

1. In the app's **Functionality** section, select **Add** on the **OAuth** card.
2. On **Configure OAuth 2.0**, choose **Classic User OAuth**.
3. Choose `write` access so the server can use both read and write tools that
   the authorizing person has permission to use.
4. Add this redirect URL:

   ```text
   {{ gram.oauth.callback_url }}
   ```

5. Select **Save**.

<!-- screenshot: Configure OAuth 2.0 with Classic User OAuth, write access, and the redirect URL; organization-specific details redacted -->

### Copy the client credentials {#copy-client-credentials}

The Client Secret is a password. Store it in a password manager and do not
share it with users.

Copy the **Client ID** and **Client Secret** to the password manager. You need
both when you [connect PagerDuty's
credentials](speakeasy.md#connect-speakeasy-credentials).

<!-- screenshot: the credentials window with the Client ID and Client Secret fully redacted -->
