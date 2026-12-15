# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On the **MCP Catalog** page, enter `Fly.io` in **Search MCP servers...**.
5. Open the **Fly.io** entry and select **Add**.
6. In **Add to Project**, under **Identity**, keep **User Identity** selected.
7. Select **Add to Project**. If the button says **Continue**, select it, then select **Skip** on the **Guardrails** step.
8. After **Added to your project** appears, select **View server**. If the server was added but held disabled until credentials are set up, select **Finish setup** instead.

Speakeasy discovers Fly.io's OAuth server and registers a client automatically. There is no **Client ID**, client secret, or Fly.io API token to paste.

<!-- screenshot: Fly.io catalogue entry and Add to Project with User Identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open the server's **Settings**, then go to **Sign-in > Credentials**.
2. Check for an enabled Fly.io credential that matches this server. If one exists, keep it and continue to step 7.
3. If a matching credential exists but is off, use its **Turn on** switch rather than creating another credential, then continue to step 7.
4. If no matching credential exists, select **Add credential**, then choose **Each person's own account**.
5. Keep the Fly.io sign-in detected from this server.
6. If a matching credential from an earlier Fly.io connection is available, choose **New from existing** and select it. Otherwise, choose **New from scratch**, then choose **Dynamic Client Registration (DCR)** so Speakeasy can register the client automatically. Select **Add credential**.
7. If the server is disabled, go to **General > Availability**, select **Enabled**, and select **Save**. If prompted to confirm the change, select **Continue**.
8. Open the server's **Inspect** tab. If **Connect account** appears, select it. In the browser, sign in to Fly.io, complete any organization SSO verification, and choose the intended organization. The default request includes destructive or sensitive permissions such as deleting apps, deleting secrets, and executing commands on Machines. Remove those permissions unless this connection needs them, review the remaining apps, Sprites, products, and operations, and approve access. Return to **Inspect**.

Each person signs in with their own Fly.io account. Their existing organization role and the grant they approve both limit access. Selecting an organization does not grant permissions the person does not already have.

<!-- screenshot: Inspect showing Connect account before Fly.io authorization; no account details -->
<!-- screenshot: Fly.io browser authorization showing the selected resource types and least-privilege access; no organization details -->
<!-- screenshot: Settings > Sign-in > Credentials showing an enabled matching Fly.io credential; values redacted -->

### Verify the authenticated connection without changes {#verify-the-authenticated-connection-without-changes}

1. Open the Fly.io server's **Inspect** tab.
2. Search the tool list for `list_sprites` and select it. Seeing the tool confirms protocol connectivity and tool loading, but it does not prove an authenticated tool call succeeds.
3. Keep the **Run** tab open and select **Execute tool**. Do not execute a create, update, delete, command, file, service, secret, deployment, or other write-capable tool.
4. Confirm that the result lists only Sprites covered by the approved grant, and check the organization against the one intended during sign-in. An empty list is valid when the grant contains no Sprites.

A successful `list_sprites` result verifies authenticated, read-only access without creating, changing, waking, or deleting a Sprite. If execution fails, treat the connection as unverified and check the Fly.io sign-in, organization membership, SSO verification, and approved grant.

This guide covers setup and read-only verification only. For anything beyond it — billing, tool behavior, permissions, and limits — see the [Fly MCP guide](https://mcp.fly.io/guide.md).
