---
setup_version: 1
---

# Set up Speakeasy-hosted Google Slides

Use a Google Cloud project associated with your Google Workspace organization where you can enable services, configure an **Internal** app in **Google Auth platform**, and create OAuth credentials. Sign in to the [Google Cloud console](https://console.cloud.google.com), select that project in the console toolbar, and keep it selected throughout these steps. Each connecting person must belong to the organization and needs access to the presentations they will use.

### Enable the Google Slides API {#enable-google-slides-apis}

1. Open **APIs & Services** > **API Library**.
2. In **Search for APIs & Services**, search for `Google Slides API`.
3. Open **Google Slides API**.
4. Click **Enable**. If the API is already enabled, continue.

You need `serviceusage.services.enable`, normally through **Service Usage Admin** or **Owner**.

<!-- screenshot: Google Slides API showing its enabled state -->

### Configure the OAuth consent screen {#configure-oauth-consent}

Before configuring the consent screen, obtain approved support and contact addresses. Google says an OAuth consent screen cannot be removed after it is configured.

1. Open **Google Auth platform** > **Branding**.
2. If the page says **Google Auth Platform not configured yet**, click **Get Started**.
3. Under **App Information**, enter `Speakeasy-hosted Google Slides` in **App name**.
4. Choose an approved **User support email**.
5. Click **Next**.
6. Under **Audience**, select **Internal**. This limits authorization to people in the Google Workspace organization associated with the project.
7. Click **Next**.
8. Under **Contact Information**, enter an approved monitored **Email address**.
9. Click **Next**.
10. Under **Finish**, review the Google API Services User Data Policy.
11. With organizational approval, select **I agree to the Google API Services: User Data Policy**.
12. Click **Continue**.
13. Click **Create**.

If **Google Auth platform** was already configured, confirm its **Audience** is **Internal** and retain its approved **Branding**. If the audience is not **Internal**, do not continue in that project. Select another project associated with your organization whose Google Auth application has an **Internal** audience, then return to [Enable the Google Slides API](#enable-google-slides-apis) so the API and OAuth client use the same project.

Then configure access:

1. Open **Data Access**.
2. Click **Add or Remove Scopes**.
3. Under **Manually add scopes**, paste these two scope URLs:

   ```
   https://www.googleapis.com/auth/presentations.readonly
   https://www.googleapis.com/auth/presentations
   ```

4. Click **Add to Table**.
5. Click **Update**.
6. Click **Save**.

<!-- screenshot: Data Access with the two Google Slides scopes selected -->

### Create the OAuth client {#create-oauth-client}

1. Open **Google Auth platform** > **Clients**.
2. Click **Create client**.
3. In **Application type**, select **Web application**.
4. In **Name**, enter a recognizable name such as `Speakeasy AI Control Plane`.
5. Under **Authorized redirect URIs**, click **+ Add URI**.
6. In **URIs**, enter:

   ```
   {{ gram.oauth.callback_url }}
   ```

Do not add an **Authorized JavaScript origins** value. Prepare an approved secret store before creating the client. Google shows the client secret only when it is created; you cannot view or download it again.

7. Select **Use this client for an AI-powered agent**.
8. Click **Create**. This opens **OAuth 2.0 client created**.

<!-- screenshot: Create client with Web application and the callback template under Authorized redirect URIs -->

### Copy the OAuth credentials {#copy-oauth-credentials}

1. In **OAuth 2.0 client created**, copy **Client ID** to the approved secret store.
2. Under **Client secrets**, copy **Client secret** to the same store.

If the dialog closes before you copy the secret:

1. Open **Google Auth platform** > **Clients**.
2. Select the client you created.
3. On the client details page, click **Add Secret**.
4. Copy the new secret to the approved secret store.

Continue to [Add the server in Speakeasy](speakeasy.md#add-server-in-speakeasy).

<!-- screenshot-exception: do not capture a dialog containing a client secret -->
