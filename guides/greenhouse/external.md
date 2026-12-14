---
setup_version: 1
---

# Greenhouse

Use a Greenhouse Recruiting organization on the Core, Plus, or Pro tier. You need permission to add and configure the server in the intended Speakeasy project. A Greenhouse **Site Admin** must approve the Speakeasy client and review the organization's MCP scopes before users connect. Allow redirects and popups in the browser. Each user then authorizes with the email address tied to their own Greenhouse Recruiting account.

### Approve the Speakeasy client {#approve-speakeasy-client}

Every client needs an approved redirect URL before anyone in the organization can connect it.

1. In Greenhouse Recruiting, go to **Dev Center > MCP Access**.
2. Open the **Clients** tab.
3. Select **Add client**.
4. Enter `Speakeasy AI Control Plane` as the client name. The description is optional.
5. Paste the entire **Redirect URL pattern** copied from **Add MCP client** into the redirect URL pattern field. If you are following the manual path, use this callback as the pattern:

   ```text
   {{ gram.oauth.callback_url }}
   ```

6. Select **Save**.

The redirect URL pattern must match the callback shown in the Greenhouse setup wizard. If sign-in reports a redirect URL error, confirm that this client still exists and that its saved pattern matches the callback.

<!-- screenshot: Greenhouse Dev Center > MCP Access > Clients with Add client open and the Speakeasy name and redirect URL pattern visible; hide unrelated clients and organization data -->

### Review MCP scopes {#review-mcp-scopes}

In **Dev Center > MCP Access**, review the scopes available to your organization.

If no Site Admin has configured this page, Greenhouse applies its default read-only scopes for listing applications, candidates, job interview stages, jobs, rejection reasons, scorecards, and users.

If scopes were configured previously, review the current selection with the Site Admin. The saved selection replaces the defaults and becomes the most any user can authorize. Saving with no scopes selected removes access to all Greenhouse data. You do not need to change the organization's scopes for the connection check because **Test connection** does not invoke a Greenhouse tool.

<!-- screenshot: Greenhouse Dev Center > MCP Access showing the scope controls; hide organization data -->
