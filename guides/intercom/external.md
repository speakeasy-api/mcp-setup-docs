---
setup_version: 1
---

# Set up Intercom

You need an Intercom workspace hosted in the US or EU, the workspace ID, access to Intercom Customer Support, and an Intercom account that can authorize access to the intended workspace. Intercom registers the Speakeasy OAuth Client automatically, so you do not create a Developer Hub app or copy a Client ID or secret.

### Identify the workspace region {#identify-workspace-region}

1. Open the intended Intercom workspace.
2. Inspect its hostname in the browser address bar.
3. Record the matching remote URL:
   - For `app.intercom.com`, record `https://mcp.intercom.com/mcp`.
   - For `app.eu.intercom.com`, record `https://mcp.eu.intercom.com/mcp`.
4. If the hostname is `app.au.intercom.com`, stop. Intercom does not support its MCP server for Australian-hosted workspaces.

If Intercom cannot find the workspace:

1. Return to [Intercom's sign-in page](https://app.intercom.com/admins/sign_in).
2. Under **Your account region**, select the region matching the workspace URL: **United States**, **Europe**, or **Australia**.
3. Sign in again.

<!-- screenshot: the intended workspace URL with tenant-identifying path details obscured, or the sign-in page with Your account region expanded -->

### Allow the Speakeasy callback {#allow-speakeasy-callback}

Intercom supports Dynamic Client Registration, but it accepts non-local OAuth callbacks only after adding them to its allowlist.

1. Copy the complete Speakeasy callback URL:

   ```
   {{ gram.oauth.callback_url }}
   ```

2. Have the Intercom workspace ID ready.
3. Contact Intercom Customer Support through the Messenger in the lower-right corner of [Intercom's MCP documentation](https://developers.intercom.com/docs/guides/mcp).
4. Ask Intercom to allowlist the complete callback URL for a Speakeasy AI Control Plane OAuth Client. Include:
   - The complete callback URL.
   - The environment served by the callback URL, such as production or staging.
   - The Intercom workspace ID.
   - That the Client connects the workspace's Intercom MCP server to Speakeasy for use by authorized members of your organization.
5. Wait for Intercom to confirm the allowlist entry before continuing.

You need only one allowlist request for both the US and EU MCP endpoints. Intercom does not publish a turnaround time.

<!-- screenshot: Intercom Messenger with the callback allowlist request drafted; obscure the workspace ID -->
