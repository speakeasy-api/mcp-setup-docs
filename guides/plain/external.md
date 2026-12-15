---
setup_version: 1
---

# Plain

### Confirm the Plain prerequisites {#confirm-plain-prerequisites}

Before adding Plain, confirm these prerequisites:

- The intended Plain workspace already exists.
- Each person who will use the server has an existing Plain account with access to that workspace.
- Each person's Plain role permits the actions they intend to perform through the server. Plain applies that person's existing role and permissions to every MCP tool; there is no separate MCP permission grant.

You do not need to create an API key or OAuth app.

<!-- screenshot-exception: These are account and policy checks rather than one stable setup screen. -->

### Complete the first sign-in {#complete-first-sign-in}

After an administrator [connects the server's identity settings](speakeasy.md#connect-speakeasy-credentials), ask the connected client to call Plain's `getMyWorkspace` tool. This read-only request triggers sign-in for a person who has not connected yet.

Plain opens in a browser. Sign in with the person's existing Plain account and choose the intended workspace. If the account cannot access that workspace, ask a Plain administrator to grant access or adjust the person's role, then retry.

<!-- screenshot: Plain's workspace chooser after account sign-in, with account and workspace details redacted -->

### Verify the connected workspace {#verify-connected-workspace}

After sign-in, the client completes the `getMyWorkspace` call. Compare the returned workspace name and ID with the intended workspace. The tool only retrieves the connected workspace identity; it does not create, update, or delete Plain data.

If it returns the wrong workspace, disconnect the person's Plain credential, reconnect it, and choose the intended workspace during browser sign-in.

<!-- screenshot: the client result from getMyWorkspace, with the workspace name and ID redacted -->
