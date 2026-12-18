---
research_version: 1
slug: google-calendar-speakeasy-hosted
researched_at: 2026-12-18T06:37:02Z
---

# Google Calendar (Speakeasy-hosted) — Research Dossier

## Server facts

- **Remote URL:** `https://catalog.speakeasy.com/calendar/mcp`.
- **Transport:** Streamable HTTP.
- **Server:** Speakeasy's hosted Google Calendar MCP server, catalogue key `com.speakeasy/google-calendar`. Its catalogue description covers Calendar events and availability. It is distinct from Google's hosted Calendar MCP server at `https://calendarmcp.googleapis.com/mcp/v1self`, which the `google-calendar` guide documents.
- **Authentication:** delegated Google OAuth 2.0 with a manually registered Web application client. Each person signs in with their own Google account, so Calendar sharing and Google Workspace policy continue to determine the calendars and events they can access.
- **Google API:** enable the Google Calendar API (`calendar.googleapis.com`) in the project that owns the OAuth client.
- **OAuth scopes:**
  - `https://www.googleapis.com/auth/calendar.calendarlist.readonly` lists the calendars available to the person.
  - `https://www.googleapis.com/auth/calendar.events.readonly` reads events from calendars available to the person.
  - `https://www.googleapis.com/auth/calendar.freebusy` reads availability, matching the hosted server's advertised availability operation.
  - `https://www.googleapis.com/auth/calendar.settings.readonly` reads Calendar settings. The hosted server's `suggest_time` operation reads the person's Calendar time zone when the caller omits one, and returns 403 without this scope.
  - Configure the same four Calendar scopes on the Google consent screen and the Speakeasy credential. They do not grant permission to modify events.
- **Audience:** choose **Internal** for people in the Google Cloud project's organization, or **External** for other Google accounts. An External app in **Testing** supports at most 100 test users. For scopes beyond basic identity, Testing authorizations generally expire after seven days.
- GRW-660 states that `catalog.speakeasy.com` is reachable only on Speakeasy's network. Failure to resolve it from a public network is therefore not evidence that the endpoint is unavailable.

## Credential flow

A Google Cloud administrator enables the Calendar API, configures the Google Auth platform, adds the four Calendar scopes for calendar lists, read-only events, availability, and settings, and creates an OAuth 2.0 **Web application** client.

Google generates:

| Value | Origin |
| --- | --- |
| Client ID | **OAuth client created** dialog in {#create-oauth-client} |
| Client secret | **OAuth client created** dialog in {#create-oauth-client} |
| Scopes | `calendar.calendarlist.readonly`, `calendar.freebusy`, `calendar.events.readonly`, and `calendar.settings.readonly` |

Paste `{{ gram.oauth.callback_url }}` into **Authorized redirect URIs** while creating the Web application client. Google requires an exact redirect URI match. Each person then authorizes the connection with their own Google account.

## Console walkthrough

Sign in at `https://console.cloud.google.com` and select the project that will own the Calendar API and OAuth client. Creating a new project is optional; Google documents **Menu > IAM & Admin > Create a Project** when separation from an existing project is needed.

### Enable the Google Calendar API {#enable-calendar-api}

Open **Menu > APIs & Services > Library**, select **Google Workspace > Google Calendar API**, and click **Enable**. The direct enablement flow is `https://console.cloud.google.com/flows/enableapi?apiid=calendar.googleapis.com`.

### Configure the OAuth consent screen {#configure-oauth-consent}

Open **Menu > Google Auth platform > Branding**. If **Google Auth platform not configured yet** appears, click **Get Started**. Under **App Information**, enter an **App name** and choose a **User support email**, then use **Next**. Under **Audience**, choose **Internal** or **External**, then use **Next**. Under **Contact Information**, enter an email, use **Next**, select **I agree to the Google API Services: User Data Policy**, click **Continue**, and click **Create**.

For an External app in Testing, open **Audience > Test users**, click **Add users**, add every Google account that will test the connection, and click **Save**.

Open **Data Access**, click **Add or Remove Scopes**, and manually add `https://www.googleapis.com/auth/calendar.calendarlist.readonly`, `https://www.googleapis.com/auth/calendar.freebusy`, `https://www.googleapis.com/auth/calendar.events.readonly`, and `https://www.googleapis.com/auth/calendar.settings.readonly`. Click **Add to Table**, **Update**, then **Save**.

### Create the OAuth client {#create-oauth-client}

Open **Menu > Google Auth platform > Clients**, click **Create Client**, choose **Web application**, and enter a recognizable **Name**. Under **Authorized redirect URIs**, click **Add URI** and enter `{{ gram.oauth.callback_url }}` exactly. Select **Use this client for an AI-powered agent**. Prepare an approved secret store before clicking **Create**: the **OAuth client created** dialog displays the client secret only once. Copy the client ID and client secret from that dialog. If the dialog closes before the secret is copied, open the client, click **Add Secret**, and store the new secret.

Google says redirect URI changes can take from five minutes to several hours to propagate.

### Allow the app in Google Workspace when required {#allow-workspace-app}

If Google Workspace API controls block Calendar scopes or unconfigured apps, a Service Settings administrator opens `admin.google.com`, then **Security > Access and data control > API controls > Manage App Access**. Click **Configure new app**, enter the OAuth client ID, click **Search**, select the matching app and organizational units, and use **Continue**. Choose **Specific Google data** under **Access to Google data**. Allow only the four Calendar scopes plus the `openid`, `userinfo.email`, and `userinfo.profile` scopes required for Google Sign-In. Click **Continue**, review the settings, and click **Finish**. Google's documentation says **Trusted** permits access across all Google Workspace services, so it is broader than this connection requires.

## Speakeasy setup

Use the canonical catalogue and manual OAuth flow from `doctrine/speakeasy-setup.md`:

- Choose **From the catalog**, search for Google Calendar, and add the Speakeasy-hosted entry whose endpoint is `https://catalog.speakeasy.com/calendar/mcp`.
- Choose **User identity** when it is offered.
- Create or enable a credential for `https://accounts.google.com`, with **Each person's own account** and manual client registration.
- Enter the Google client ID and client secret.
- Enter the same four Calendar scopes under **Scopes**, space-separated on one line. Do not leave the field blank.
- Enable the server under **Settings > General > Availability** if it remains disabled.
- At first connection, have each person complete Google's browser authorization with an account that can access the intended calendars and events.

## Research limitations

- The endpoint was not reachable from the research environment. GRW-660 explains that it is available only on Speakeasy's network, so no endpoint-health conclusion was drawn and its OAuth challenge could not be observed in this run.
- The catalogue entry does not publish a tool inventory, so the guide does not invent tool names or claim capabilities beyond events and availability.
- The hosted endpoint's OAuth challenge and private implementation were not available as public evidence. Three scopes come from Google's Calendar MCP setup documentation. Hosted-server validation adds `calendar.settings.readonly` for the user's default Calendar time zone and uses `calendar.freebusy` for the server's availability operation.

## Operator decisions

- Use `google-calendar-speakeasy-hosted` rather than `google-calendar`: the existing slug documents Google's different MCP server and endpoint.
- Use a manual Google OAuth client and delegated user identity so each person's existing Calendar permissions remain the authorization boundary.
- Use four read-only Calendar scopes: Google's calendar-list and event scopes, plus the hosted server's advertised `calendar.freebusy` scope and `calendar.settings.readonly` for default-time-zone lookup. This supports events and availability without granting event modification.

## Provenance

- Speakeasy MCP catalogue entry, `server/internal/mcpregistry/catalogue/entries/com.speakeasy/google-calendar/versions/1.0.0.json` — observed 2026-12-18; remote URL, transport, title, hosted ownership, and events-and-availability capability.
- `https://developers.google.com/workspace/calendar/api/guides/configure-mcp-server` — observed 2026-12-18; Calendar API enablement, the three read-only scopes, and AI-powered agent OAuth client requirement.
- `https://developers.google.com/workspace/guides/create-project` — observed 2026-12-18; Google Cloud project path.
- `https://developers.google.com/workspace/guides/enable-apis` — observed 2026-12-18; API Library path and enablement flow.
- `https://developers.google.com/workspace/guides/configure-oauth-consent` — observed 2026-12-18; Google Auth platform Branding, Audience, test-user, and Data Access paths.
- `https://developers.google.com/workspace/guides/create-credentials` — observed 2026-12-18; Web application client and authorized redirect URI steps.
- `https://developers.google.com/workspace/calendar/api/guides/api-specific-auth` — observed 2026-12-18; Calendar scope capabilities and sensitivity classification.
- `https://developers.google.com/workspace/calendar/api/v3/reference/settings/get` — observed 2026-12-18; `calendar.settings.readonly` authorizes Calendar settings reads.
- `https://support.google.com/cloud/answer/15549945?hl=en` — observed 2026-12-18; Internal and External audience behavior, Testing limits, and authorization expiry.
- `https://support.google.com/cloud/answer/15549257?hl=en` — observed 2026-12-18; exact-match redirect URI requirements and propagation timing.
- `https://support.google.com/a/answer/7281227?hl=en` — observed 2026-12-18; Workspace API controls and **Manage App Access** path.
- `https://accounts.google.com/.well-known/openid-configuration` — observed 2026-12-18; Google authorization-server discovery.
- GRW-660 — observed 2026-12-18; sanitized ticket source establishing that the hosted endpoint is available only on Speakeasy's network and is distinct from the provider's own MCP server.
- PR #372 hosted-server review — observed 2026-12-18; confirmed `calendar.freebusy` for availability, `calendar.settings.readonly` for default-time-zone lookup in `suggest_time`, and scope-limited Workspace access.
- `doctrine/speakeasy-setup.md` — observed 2026-12-18; current catalogue and manual OAuth setup flow.
