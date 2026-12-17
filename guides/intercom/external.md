---
setup_version: 1
---

# Connect Intercom to the Speakeasy AI Control Plane

You need an active account in an Intercom workspace hosted in the US or EU. Intercom does not name a required plan or administrator role.

Sign in to the intended workspace before adding the server in Speakeasy.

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
