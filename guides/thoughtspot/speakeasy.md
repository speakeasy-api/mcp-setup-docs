# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

In the MCP Catalog, find **ThoughtSpot** and select **Add**. Speakeasy creates the server in a disabled state and opens **Setup**.

1. Review the setup plan and continue to OAuth client registration.
2. Open the link to ThoughtSpot's registration page at `https://agent.thoughtspot.app/clients`.
3. Copy the **API callback URL** supplied by the wizard and paste it into ThoughtSpot's **Redirect URIs**.
4. In **ThoughtSpot Instance URL (Optional)**, enter the intended instance URL to associate this client with that instance. If you leave it blank, each user must enter the instance URL during sign-in.
5. Keep **Token Endpoint Auth Method** set to `client_secret_basic`.
6. Leave **Scope (Optional)** blank.
7. Under **Grant Types**, select `authorization_code` and `refresh_token`.
8. Under **Response Types**, select `code`.
9. Select **Register Client**, then immediately copy the one-time **OAuth Client ID** and **OAuth Client Secret** into the wizard. ThoughtSpot does not show these values again.
10. Continue to the shared credential flow. Create or reuse the custom authorization server for `https://agent.thoughtspot.app`, then commit the Manual client for **Each user**.
11. Sign in to ThoughtSpot and run the wizard's connection test. Complete setup only after the test succeeds.

After setup completes, use the [read-only intended-instance check](#verify-intended-instance).

## Manual setup in Speakeasy

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `ThoughtSpot`.
5. Open the ThoughtSpot entry and select **Add**.
6. Under **Identity**, select **User identity** if the identity choice appears.
7. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
8. If **Added to your project** appears, select **View server**. If the server is added but disabled pending identity setup, select **Finish setup** to open its settings.

The catalogue entry uses only this fixed endpoint:

```text
https://agent.thoughtspot.app/mcp
```

This manual path is the fallback when you do not use guided setup. The catalogue omits authentication-discovery fields because ThoughtSpot's MCP endpoint does not publish protected-resource metadata. Do not substitute ThoughtSpot's SSE, bearer-token, or versioned endpoints; they are not part of this catalogue entry.

<!-- screenshot: ThoughtSpot catalogue entry with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

ThoughtSpot's MCP endpoint does not expose the protected-resource metadata needed for automatic OAuth discovery, so automatic DCR is unavailable in this catalogue flow. Configure the supported manual OAuth client instead.

First create the authorization server:

1. Open the ThoughtSpot server's **Settings > Sign-in > Credentials** and select **Add credential**.
2. Choose **Each person's own account**, then **New from scratch**.
3. Open **Choose an authorization server** and select **Create a custom authorization server**.
4. On the authorization-server page, select **New Authorization Server**.
5. In **Issuer URL**, enter:

   ```text
   https://agent.thoughtspot.app
   ```

6. Select **Discover**.
7. Under **Endpoints**, verify these discovered values:

   - **Authorization Endpoint**: `https://agent.thoughtspot.app/authorize`
   - **Token Endpoint**: `https://agent.thoughtspot.app/token`

8. Select **Create**. Speakeasy opens the new authorization server's detail page.

Next add the manual client to that authorization server:

1. On the authorization server detail page, select the **Clients** tab, then select **New Client**.
2. Under **Signs in as**, choose **Each user**.
3. For **Client type**, select **Manual**.
4. Paste the [OAuth Client ID](external.md#register-oauth-client) into **Client ID**.
5. Paste the **OAuth Client Secret** into **Client Secret**. The secret is required because the ThoughtSpot client uses `client_secret_basic`.
6. For **Token endpoint auth method**, select `client_secret_basic`.
7. Leave the scope override blank because ThoughtSpot does not document an OAuth scope for this server.
8. Select **Create**. The client sheet closes and the new Manual client appears on the **Clients** tab.

Finally attach that existing client to ThoughtSpot:

1. Return to **MCP**, open the ThoughtSpot server, then open **Settings > Sign-in > Credentials** and select **Add credential**.
2. Choose **Each person's own account**, then **New from existing**.
3. Under **Copy from (required)**, choose the Manual client you created for `https://agent.thoughtspot.app`.
4. Select **Add credential**.
5. Open **Settings > General > Availability**, choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, ThoughtSpot opens in their browser for sign-in. If you associated the ThoughtSpot instance URL during client registration, ThoughtSpot uses that instance. If you left it blank, the user must enter the instance URL before signing in. Their existing ThoughtSpot permissions continue to control which models and tables they can access.

<!-- screenshot: ThoughtSpot Sign-in credentials using the agent.thoughtspot.app authorization server and existing Manual client; client values redacted -->

## Verify the intended instance {#verify-intended-instance}

After signing in through guided or manual setup, verify that the connection uses the intended ThoughtSpot instance:

1. In the assistant, ask it to list the available ThoughtSpot data models without creating or changing anything. This reads the data models your account can access and works with both the baseline and Spotter 3 server versions.
2. Confirm that a model you know exists in the intended instance appears in the response.
3. If it does not appear, confirm the instance URL used during OAuth, reconnect the credential, and repeat the same list request.

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [ThoughtSpot's MCP documentation](https://developers.thoughtspot.com/docs/mcp-integration).
