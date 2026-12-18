# Speakeasy setup

### Add the server in Speakeasy {#add-server-in-speakeasy}

1. In the Speakeasy AI Control Plane sidebar, under **MCP Gateway**, select **MCP**.
2. Select **Add new** to open **Add MCP server**.
3. Choose **From the catalog**.
4. On **MCP Catalog**, search for `AWS`.
5. Open the **AWS** entry.
6. Select **Add**.
7. Under **Select endpoints to include**, select the endpoint for your preferred AWS Region, then select **Continue**. The catalogue offers US East (N. Virginia), US West (Oregon), Asia Pacific (Singapore, Sydney, and Tokyo), and Europe (Frankfurt, Ireland, and London).
8. In the **Add to Project** dialog, under **Identity**, keep **User identity** selected.
9. Select **Add to Project**. If the button says **Continue** instead, select it, then select **Skip** on **Guardrails**.
10. If the server is added but remains disabled because identity setup did not finish, select **Finish setup** to open the credential settings below. Otherwise, after **Added to your project** appears, select **View server**.

Speakeasy discovers the AWS Sign-in authorization server for the selected Region and configures **Dynamic Client Registration (DCR)**. There is no client ID or secret to paste.

<!-- screenshot: the AWS catalog entry with one regional endpoint and User identity selected -->

### Connect your credentials {#connect-speakeasy-credentials}

Speakeasy normally configures the AWS credential while adding the server. For manual recovery, match the selected catalogue endpoint to its AWS Sign-in issuer:

| AWS Region | Catalogue endpoint | AWS Sign-in issuer |
| --- | --- | --- |
| US East (N. Virginia), `us-east-1` | `https://aws-mcp.us-east-1.api.aws/mcp` | `https://us-east-1.oauth.signin.aws` |
| US West (Oregon), `us-west-2` | `https://aws-mcp.us-west-2.api.aws/mcp` | `https://us-west-2.oauth.signin.aws` |
| Asia Pacific (Singapore), `ap-southeast-1` | `https://aws-mcp.ap-southeast-1.api.aws/mcp` | `https://ap-southeast-1.oauth.signin.aws` |
| Asia Pacific (Sydney), `ap-southeast-2` | `https://aws-mcp.ap-southeast-2.api.aws/mcp` | `https://ap-southeast-2.oauth.signin.aws` |
| Asia Pacific (Tokyo), `ap-northeast-1` | `https://aws-mcp.ap-northeast-1.api.aws/mcp` | `https://ap-northeast-1.oauth.signin.aws` |
| Europe (Frankfurt), `eu-central-1` | `https://aws-mcp.eu-central-1.api.aws/mcp` | `https://eu-central-1.oauth.signin.aws` |
| Europe (Ireland), `eu-west-1` | `https://aws-mcp.eu-west-1.api.aws/mcp` | `https://eu-west-1.oauth.signin.aws` |
| Europe (London), `eu-west-2` | `https://aws-mcp.eu-west-2.api.aws/mcp` | `https://eu-west-2.oauth.signin.aws` |

If automatic setup did not finish, ask a Speakeasy organization administrator to complete these steps:

1. Open **Settings > Sign-in > Credentials**.
2. Find a credential for the AWS server that uses **Dynamic Client Registration (DCR)** and the AWS Sign-in issuer mapped to the selected catalogue endpoint in the table above.
3. If a matching credential is enabled, skip to step 9. If it is disabled, select **Turn on**, then skip to step 9.
4. Only if there is no matching credential, select **Add credential**.
5. Choose **Each person's own account**, then **New from scratch**.
6. Copy the AWS Sign-in issuer mapped to the selected catalogue endpoint in the table above into **Issuer URL**.
7. Choose **Dynamic Client Registration (DCR)**. There is no client ID or secret to enter.
8. Leave **Scopes** empty, then finish adding the credential.
9. If the server is still disabled, open **Settings > General > Availability**.
10. Choose **Enabled**, select **Save**, then select **Continue** if prompted.

The first time each person uses the server, AWS Sign-in opens in their browser. They sign in with the intended AWS identity, review the consent page, and authorize access.

<!-- screenshot: Sign-in > Credentials showing the regional AWS Sign-in DCR credential -->

This guide covers setup only. For anything beyond it — billing, tool behavior, limits — see [AWS's MCP documentation](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html).
