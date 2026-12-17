# Speakeasy setup

## Guided setup (recommended) {#guided-setup}

### Add the server in Speakeasy {#add-server-in-speakeasy}

In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select
**MCP**, then click **Add new** to open **Add MCP server**.

1. Choose **From the catalog**.
2. On the **MCP Catalog** page, search for `BigQuery` in **Search MCP servers...**.
3. Open the **BigQuery** catalog entry and click **Add**.
4. In **Add to Project**, confirm **User Identity**. A single BigQuery install
   selects it by default.
5. Click **Add to Project**.
6. If **Guardrails** appears, finish it or click **Skip for now**.

Speakeasy opens the server's **Setup** page directly.

<!-- screenshot: the BigQuery catalog entry's Add to Project dialog with User Identity selected -->

### Complete the setup wizard {#complete-guided-setup}

The wizard keeps the Google Cloud preparation, OAuth client registration, and
connection check in one sequence:

1. Review **Setup plan**, then continue through **Prepare Google Cloud** and
   **Configure OAuth consent**. These tasks cover the same provider setup as
   [Enable the BigQuery API](external.md#enable-bigquery-api),
   [Grant the BigQuery MCP roles](external.md#grant-bigquery-mcp-roles), and
   [Configure the OAuth consent screen](external.md#configure-oauth-consent).
2. In **Create OAuth client**, use the displayed **Authorized redirect URI**
   when you create the Web application client. If you already completed
   [Create the OAuth client](external.md#create-oauth-client), continue with
   that client.
3. In **Enter app credentials**, paste the value from Google into **Client ID**,
   then paste the one-time secret into **Client Secret**. Google requires both
   values. The wizard displays the BigQuery scope used by the connection:

   ```text
   https://www.googleapis.com/auth/bigquery
   ```

4. Continue to **Connect and test**. Confirm **App credentials** shows
   **Saved**, then click **Sign in** beside **Google BigQuery sign-in**.
5. Complete Google's browser authorization with an account granted the roles
   in [Grant the BigQuery MCP roles](external.md#grant-bigquery-mcp-roles). An
   **External** app in **Testing** also requires that account under **Test
   users**.
6. Back in **Connect and test**, click **Test connection** beside **Connection
   test**.

<!-- screenshot: BigQuery Setup on Enter app credentials with Client ID and Client Secret fields; credential values redacted -->

## Manual setup {#manual-setup}

Use this fallback if **Setup** does not open, you skipped the wizard, or you
need to replace the saved credentials.

### Connect your credentials {#connect-speakeasy-credentials}

Open the server's **Settings** and find the **Identity** section.

1. Select **User Identity**.
2. Under **Choose an identity provider**, choose the Google provider
   (`https://accounts.google.com`). A new provider shows **Will be created**.
3. Choose **Manual**.
4. Paste the **Client ID** from
   [Copy the client credentials](external.md#copy-client-credentials) into
   **Client ID**.
5. Paste the **Client secret** into **Client secret**. Google requires this
   value even though the field shows "Optional".
6. Under **Advanced > Scope**, enter this value. Do not leave **Scope** blank.

   ```text
   https://www.googleapis.com/auth/bigquery
   ```

7. Click **Save**. If asked to confirm, click **Save changes**.
8. Open **Settings > Danger Zone > Server Availability** and turn on **Enable
   MCP server** so it shows **Enabled**.

At first connection, complete Google's browser authorization with an account
granted the required roles. To verify the manual connection, use your connected
MCP client to run `list_dataset_ids` with your Google Cloud project ID as
`projectId`. A successful response can contain an empty list. Listing the
server's available tools is not enough to verify sign-in because Google allows
that without authentication.

<!-- screenshot: Settings > Identity with User Identity, the Google provider, and Manual selected; credentials redacted -->

This guide covers setup only. For anything beyond it — billing, tool behavior,
limits — see [Google's BigQuery MCP documentation](https://docs.cloud.google.com/bigquery/docs/use-bigquery-mcp).
