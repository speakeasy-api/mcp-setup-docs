# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select
   **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `PagerDuty`.
5. Open the **PagerDuty** entry and select **Add**.
6. If **Select endpoints to include** appears, keep the US endpoint selected
   and select **Continue**.
7. Under **Identity**, select **User identity**.
8. Select **Add to Project**. If the button says **Continue**, select it, then
   select **Skip** on **Guardrails**.
9. If the server is added but remains disabled, select **Finish setup** to open
   **Settings**. If **Added to your project** appears, select **View server**.

PagerDuty requires a manually registered OAuth client for clients outside its
published CIMD list, so automatic registration cannot finish the sign-in setup.
The server can remain disabled until you add the credentials.

<!-- screenshot: the PagerDuty catalog entry with User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

1. Open **Settings > Sign-in > Credentials**.
2. Look for a PagerDuty credential that uses **Manual** registration and whose
   Client ID matches the PagerDuty app you registered. Keep it when it is
   enabled, or select **Turn on** when it is disabled.
3. If a PagerDuty credential uses automatic CIMD registration or a different
   Client ID, turn it off. PagerDuty does not permit Speakeasy to use CIMD.
4. If no matching manual credential is enabled, select **Add credential**.
5. Choose **Each person's own account**.
6. Choose **New from scratch**.
7. Confirm the Authorization Server is:

   ```text
   https://app.pagerduty.com/global/oauth/anonymous
   ```

8. Set **Client Type** to **Manual**.
9. Paste the [PagerDuty Client ID](external.md#copy-client-credentials) into
   **Client ID**. This ID must belong to the PagerDuty app you registered.
10. Paste the [PagerDuty Client Secret](external.md#copy-client-credentials)
    into **Client Secret (optional)**. PagerDuty requires the secret.
11. Under **Scopes**, enter `write`.
12. Confirm the displayed **Redirect URI** matches the value you entered when
    you [configured OAuth](external.md#configure-oauth).
13. Select **Add credential**.

If the server remains disabled after credential setup, open **Settings >
General > Availability**, choose **Enabled**, select **Save**, then select
**Continue** if prompted. Each person signs in to PagerDuty when first prompted;
the tools act with that person's PagerDuty permissions.

<!-- screenshot: Sign-in > Credentials with the PagerDuty manual OAuth credential; credential values redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior,
limits — see [PagerDuty's MCP documentation](https://docs.pagerduty.com/ai-automation/advance/pagerduty-mcp-server).
