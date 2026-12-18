---
setup_version: 1
---

# Prepare ThoughtSpot

You need the exact HTTPS URL of the ThoughtSpot application instance your users will connect to. The instance must run `10.11.0.cl` or later. If users need Spotter 3 capabilities, it must run `26.2.0.cl` or later. Each user also needs an account that can sign in to that instance and access the required models and tables. Users who will create charts or dashboards need data-download and content-creation privileges. ThoughtSpot's official documentation does not name a required commercial edition or plan.

### Confirm the ThoughtSpot instance {#confirm-thoughtspot-instance}

1. Ask the ThoughtSpot owner for the instance's exact HTTPS URL and application version.
2. Confirm that the version is `10.11.0.cl` or later, or `26.2.0.cl` or later if users need Spotter 3 capabilities.
3. Ask each user to sign in to that instance and confirm that they can open the models and tables they need.
4. If users need to create charts or dashboards, confirm that they also have data-download and content-creation privileges.

ThoughtSpot continues to enforce each user's existing permissions, including row-level and column-level security.

<!-- screenshot-exception: The required instance URL, version, and user access are organization-specific. -->

### Register the OAuth client {#register-oauth-client}

1. Open [ThoughtSpot MCP OAuth Client Registration](https://agent.thoughtspot.app/clients).
2. In **Client Name**, enter a recognizable name such as `Speakeasy AI Control Plane`.
3. In **ThoughtSpot Instance URL (Optional)**, enter the exact URL you confirmed above. This associates the client with that instance so users do not have to enter the URL during sign-in. If you leave it blank, each user must supply the instance URL during OAuth.
4. Under **Redirect URIs**, enter:

   ```text
   {{ gram.oauth.callback_url }}
   ```

5. For **Token Endpoint Auth Method**, select `client_secret_basic`.
6. Leave **Scope (Optional)** blank. ThoughtSpot does not document a scope for this server.
7. Under **Grant Types**, select both `authorization_code` and `refresh_token`.
8. Under **Response Types**, select `code`.
9. Be ready to copy both generated credentials: ThoughtSpot shows them only once. Select **Register Client**.
10. Copy the generated **OAuth Client ID** and **OAuth Client Secret** immediately.

Store both values in your approved secret manager until you add them to Speakeasy. If either value is lost before it is stored, register a new client and use the new client ID and secret.

<!-- screenshot: ThoughtSpot MCP OAuth Client Registration with client_secret_basic, both grant types, code, blank scope, callback URI visible, and instance hostname and generated credentials redacted -->
